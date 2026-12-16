# Projeto SRE: observabilidade, SLO e resposta a incidentes

Laboratório local de SRE com uma aplicação Flask instrumentada, monitoramento com Prometheus, dashboards no Grafana e alertas enviados ao Discord pelo Alertmanager. O projeto cobre o ciclo completo: definir um SLO, alertar quando ele é violado, simular um incidente, responder com um runbook e documentar tudo em um postmortem.

## Sumário

- [Visão geral](#visão-geral)
- [Arquitetura](#arquitetura)
- [Como rodar](#como-rodar)
- [Portas](#portas)
- [SLO](#slo)
- [Alertas](#alertas)
- [Incidente simulado](#incidente-simulado)
- [Troubleshooting](#troubleshooting)
- [Próximos passos](#próximos-passos)

## Visão geral

| Componente | Função |
|---|---|
| `sre-app` (Flask) | Serviço web com as rotas `/`, `/health` e `/metrics`. Expõe as métricas `http_requests_total` e `http_request_duration_seconds` |
| Prometheus | Coleta as métricas da aplicação a cada 5 segundos e avalia as regras de alerta |
| Alertmanager | Agrupa os alertas e envia notificações (disparo e resolução) para um canal do Discord |
| Grafana | Dashboard "SRE Golden Signals" com tráfego, taxa de erro e latência p95 |

A aplicação tem uma falha controlada: a variável de ambiente `ERROR_RATE` define a fração de requisições em `/` que retornam HTTP 500. O padrão é `0.0` (serviço saudável). Aumentar esse valor simula um deploy com configuração ruim.

**Stack:** Python, Flask, prometheus_client, Docker Compose, Prometheus, Alertmanager, Grafana, Discord.

### Dashboard

O dashboard mostra três dos quatro Golden Signals: tráfego (requisições por segundo), erros (taxa de erro em %) e latência (p95 em segundos).

![Dashboard do Grafana com tráfego, taxa de erro e latência p95](docs/grafana-dashboard.png)

## Arquitetura

```mermaid
flowchart LR
    user["Usuário / script de carga"] -->|"HTTP :5000"| app["sre-app (Flask)"]
    prom["Prometheus"] -->|"coleta /metrics a cada 5s"| app
    prom -->|"alertas disparados"| am["Alertmanager"]
    am -->|"webhook"| discord["Discord #alerts"]
    grafana["Grafana"] -->|"consultas PromQL"| prom
```

Todos os serviços rodam no mesmo `docker-compose.yml`. O Prometheus lê `prometheus/prometheus.yml` (coleta e destino dos alertas) e `prometheus/alerts.yml` (regras). O Alertmanager lê `alertmanager/alertmanager.yml` e obtém a URL do webhook a partir de um arquivo separado, que fica fora do Git.

## Como rodar

### Pré-requisitos

- Docker Desktop rodando (confira com `docker info`)
- Um webhook do Discord, caso queira receber as notificações

### Passo a passo

1. Clone o repositório e entre na pasta do projeto.
2. Crie o arquivo `alertmanager/discord_webhook` contendo apenas a URL do webhook do Discord. Ele está no `.gitignore` e nunca deve ser commitado.
3. Suba os serviços:
   ```
   docker compose up -d
   ```
4. Confira se os 4 containers estão `Up`:
   ```
   docker compose ps
   ```
5. Configure o Grafana seguindo a seção [Recriando o dashboard do Grafana](#recriando-o-dashboard-do-grafana).
6. Gere tráfego para popular as métricas (PowerShell):
   ```powershell
   $erros = 0
   1..100 | ForEach-Object { try { Invoke-WebRequest -Uri http://localhost:5000 -UseBasicParsing | Out-Null } catch { $erros++ }; Start-Sleep -Milliseconds 200 }
   Write-Host "Erros: $erros de 100"
   ```

### Recriando o dashboard do Grafana

A fonte de dados e o dashboard foram criados manualmente pela interface do Grafana e ficam apenas no volume `grafana-data`, sem versionamento. Para recriá-los:

1. Acesse http://localhost:3000 com `admin`/`admin`. Esse é o login padrão do Grafana, mantido porque este é um laboratório local, sem exposição à internet.
2. Em **Connections > Data sources**, adicione uma fonte de dados do tipo Prometheus com a URL `http://prometheus:9090`.
3. Crie um dashboard chamado "SRE Golden Signals" com estes 3 painéis:

| Painel | Consulta PromQL |
|---|---|
| Requests per second | `sum(rate(http_requests_total[1m]))` |
| Error rate (%) | `(sum(rate(http_requests_total{status=~"5.."}[1m])) or vector(0)) / sum(rate(http_requests_total[1m])) * 100` |
| Latency p95 (seconds) | `histogram_quantile(0.95, sum(rate(http_request_duration_seconds_bucket[1m])) by (le))` |

### Simulando falhas

- **Alta taxa de erro:** altere `ERROR_RATE` no `docker-compose.yml` (por exemplo, `0.3` para 30% de erros), rode `docker compose up -d app` e gere tráfego.
- **Serviço fora do ar:** `docker compose stop app`. Para voltar: `docker compose start app`.

## Portas

| Serviço | Porta | Endereço |
|---|---|---|
| sre-app | 5000 | http://localhost:5000 (`/`, `/health`, `/metrics`) |
| Prometheus | 9090 | http://localhost:9090 (alertas em `/alerts`) |
| Alertmanager | 9093 | http://localhost:9093 |
| Grafana | 3000 | http://localhost:3000 |

## SLO

| Item | Definição |
|---|---|
| SLI | Proporção de requisições que não retornam status 5xx |
| SLO | 99% das requisições com sucesso em uma janela de 30 dias |
| Error budget | 1% das requisições, cerca de 7h12min de falha total em 30 dias |

SLI em PromQL:

```
sum(rate(http_requests_total{status!~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

Detalhes e o conceito de burn rate em [SLO.md](SLO.md).

## Alertas

| Alerta | Severidade | Condição | Duração |
|---|---|---|---|
| `ServiceDown` | critical | `up{job="sre-app"} == 0` (Prometheus não consegue coletar a aplicação) | 1 min |
| `HighErrorRate` | warning | Mais de 1% das requisições com 5xx em uma janela de 5 min (viola o SLO de 99%) | 2 min |

### ServiceDown disparado

Aplicação parada: o Prometheus não consegue coletar as métricas e o alerta entra em `FIRING` após 1 minuto.

![Alerta ServiceDown em FIRING no Prometheus](docs/alert-service-down.png)

### HighErrorRate disparado

Taxa de erro em torno de 10%, bem acima do limite de 1%. O alerta entra em `FIRING` após 2 minutos acima do limite.

![Alerta HighErrorRate em FIRING no Prometheus](docs/alert-error-rate.png)

### Notificação no Discord

O Alertmanager envia uma mensagem quando o alerta dispara (`FIRING`) e outra quando ele se resolve (`RESOLVED`), graças ao `send_resolved: true`. À direita, os dois alertas voltaram a `INACTIVE` após a recuperação.

![Notificações de FIRING e RESOLVED no Discord](docs/discord-notification.png)

## Incidente simulado

Em 2026-12-10, um deploy alterou `ERROR_RATE` de `0.0` para `0.3`, e cerca de 30% das requisições passaram a falhar (burn rate de aproximadamente 30x).

| Métrica | Valor |
|---|---|
| Tempo até a detecção (deploy até o alerta) | cerca de 3 minutos |
| Tempo até a mitigação (deploy até o rollback) | cerca de 13 minutos |
| Teste de carga durante o incidente | 236 falhas em 800 requisições (29,5%) |
| Teste de carga após o rollback | 0 falhas em 200 requisições |

![Dashboard e alertas durante o incidente](docs/incident-high-error-rate.png)

- [POSTMORTEM.md](POSTMORTEM.md): postmortem blameless com linha do tempo, causa raiz, o que deu certo, o que deu errado e itens de ação.
- [RUNBOOK.md](RUNBOOK.md): procedimento de diagnóstico, mitigação e verificação para os alertas `ServiceDown` e `HighErrorRate`.

## Troubleshooting

Problemas reais encontrados durante a construção do projeto.

| Problema | Causa | Solução |
|---|---|---|
| `docker start sre-app` deu "No such container" | `sre-app` era o nome da imagem; o container tinha nome aleatório | Criar com `--name` ou `container_name` no Compose |
| Só 2 containers após `docker compose up -d` | O bloco do grafana não estava salvo no compose | Salvar o arquivo e conferir com `docker compose config --services` |
| Mensagens vermelhas "Erro simulado" no PowerShell | `Invoke-WebRequest` trata o HTTP 500 como erro | Usar try/catch no script |
| `failed to connect to the docker API (dockerDesktopLinuxEngine)` | Docker Desktop não está rodando | Abrir o Docker Desktop e testar com `docker info` |
| Erro de montagem (`not a directory`) após mover a pasta do projeto | Container criado com o caminho antigo | `docker compose down` e `docker compose up -d` na pasta nova |
| Prometheus sem Alertmanager ativo | A configuração só é lida quando o container inicia | `docker compose restart prometheus` (ou `up -d --force-recreate`) |
| `ERROR_RATE` ignorado | `app.py` ainda tinha a taxa 0.10 fixa no código | Ler a variável de ambiente no `app.py` e reconstruir com `up -d --build` |
| Alerta `HighErrorRate` resolveu sozinho sem corrigir o problema | Sem tráfego, a taxa de erro não tem dados | Gerar tráfego para verificar; manter também o alerta `ServiceDown` |

## Próximos passos

- Adicionar uma sonda sintética (por exemplo, Blackbox Exporter) ou um alerta de "sem tráfego", para que o serviço seja verificado mesmo sem usuários.
- Evoluir para alertas de burn rate com múltiplas janelas.
- Provisionar a fonte de dados e o dashboard do Grafana como código, eliminando a configuração manual.
- Adicionar o quarto Golden Signal (saturação), com métricas de CPU e memória dos containers.
- Criar um pipeline de CI que valide as configurações (`promtool check rules`, `amtool check-config`) antes do deploy.
