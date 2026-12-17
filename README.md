# SRE Starter

![Docker Compose](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white) ![Prometheus](https://img.shields.io/badge/Prometheus-monitoramento-E6522C?logo=prometheus&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-dashboard-F46800?logo=grafana&logoColor=white) ![Python/Flask](https://img.shields.io/badge/Python-Flask-3776AB?logo=python&logoColor=white)

Projeto local de SRE: uma aplicação **Flask** monitorada pelo **Prometheus**, visualizada no **Grafana** e com alertas enviados ao **Discord** pelo **Alertmanager**, tudo orquestrado com **Docker Compose**.

## ✨ Destaques
- 🔁 Ciclo SRE completo: SLO, alerta, incidente, resposta e postmortem.
- 🚨 Alertas baseados no [SLO](SLO.md) de 99%, entregues no Discord.
- 🔥 Incidente simulado documentado com [postmortem](POSTMORTEM.md) e [runbook](RUNBOOK.md).
- 🎛️ Falha controlada pela variável `ERROR_RATE`, sem mudar código.
- 🔒 URL do webhook em arquivo separado, fora do Git.
- 🛠️ Problemas reais documentados no troubleshooting.

## 🏗️ Arquitetura
![Arquitetura: PowerShell gera tráfego para o site Flask; Prometheus coleta métricas e envia alertas ao Alertmanager, que avisa o Discord; Grafana consulta o Prometheus](docs/01-arquitetura.png)

| Componentes | Detalhes |
|---|---|
| `sre-app` (Aplicação Flask) | Porta 5000. Rotas `/`, `/health` e `/metrics` |
| Prometheus | Porta 9090. Coleta métricas a cada 5s e avalia os alertas |
| Alertmanager | Porta 9093. Agrupa os alertas e notifica o Discord |
| Grafana | Porta 3000. Dashboard "SRE Golden Signals" |

## 📊 Dashboard do Grafana
![Dashboard do Grafana com requisições por segundo, taxa de erro e latência p95](docs/grafana-dashboard.png)

*Três Golden Signals: tráfego, taxa de erro e latência p95.*

## 🚨 Alertas
**Prometheus** avalia as regras ➜ **Alertmanager** agrupa e roteia ➜ **Discord** recebe `FIRING` e `RESOLVED`.

| Alerta | Severidade | Condição | Dispara após |
|---|:---:|---|:---:|
| 🔴 `ServiceDown` | ![critical](https://img.shields.io/badge/critical-red) | Prometheus não consegue coletar as métricas da aplicação | ⏱️ 1 min |
| 🟠 `HighErrorRate` | ![warning](https://img.shields.io/badge/warning-orange) | Mais de 1% de respostas 5xx em 5 min (viola o SLO de 99%) | ⏱️ 2 min |

<table>
<tr>
<th width="33%">🔴 ServiceDown</th><th width="33%">🟠 HighErrorRate</th><th width="33%">💬 Discord</th>
</tr>
<tr>
<td valign="top"><a href="docs/alert-service-down.png"><img src="docs/alert-service-down.png" width="100%" alt="Alerta ServiceDown em FIRING no Prometheus"></a></td>
<td valign="top"><a href="docs/alert-error-rate.png"><img src="docs/alert-error-rate.png" width="100%" alt="Alerta HighErrorRate em FIRING no Prometheus"></a></td>
<td valign="top"><a href="docs/discord-notification.png"><img src="docs/discord-notification.png" width="100%" alt="Mensagens FIRING e RESOLVED do Alertmanager no Discord"></a></td>
</tr>
<tr>
<td align="center"><sub><em>App parada: alerta em FIRING após 1 min</em></sub></td>
<td align="center"><sub><em>~10% de erros, bem acima do limite de 1%</em></sub></td>
<td align="center"><sub><em>Aviso de disparo e de resolução no canal</em></sub></td>
</tr>
</table>

<p align="center"><sub>🔍 Clique em uma imagem para ver em tamanho real.</sub></p>

## 🔥 Incidente simulado
![Linha do tempo do incidente: deploy ruim às 20:15, alerta às ~20:18, rollback às 20:28 e recuperação às 20:29](docs/04-linha-do-tempo-incidente.png)

![Dashboard do Grafana e alerta HighErrorRate disparado durante o incidente](docs/incident-high-error-rate.png)

- Um deploy com `ERROR_RATE=0.3` fez cerca de 30% das requisições falharem.
- Detecção em ~3 min e mitigação (rollback) em ~13 min após o deploy.
- Teste de carga: 236 falhas em 800 durante o incidente; 0 em 200 após o rollback.

Detalhes no [POSTMORTEM.md](POSTMORTEM.md). Procedimento de resposta no [RUNBOOK.md](RUNBOOK.md).

## 🚀 Como rodar
1. Com o Docker Desktop rodando, clone o repositório e entre na pasta.
2. Crie o arquivo `alertmanager/discord_webhook` contendo apenas a URL do webhook do Discord.
3. Suba os serviços com `docker compose up -d` e confira com `docker compose ps`.
4. Acesse o Grafana com `admin`/`admin` (login padrão) e adicione o Prometheus (`http://prometheus:9090`) como fonte de dados.
5. Gere tráfego (PowerShell): `1..100 | ForEach-Object { try { Invoke-WebRequest http://localhost:5000 -UseBasicParsing | Out-Null } catch {}; Start-Sleep -Milliseconds 200 }`

| App | Prometheus | Alertmanager | Grafana |
|---|---|---|---|
| [5000](http://localhost:5000) | [9090](http://localhost:9090) | [9093](http://localhost:9093) | [3000](http://localhost:3000) |

## 🔒 Boas práticas de segurança
- ✅ URL do webhook em um arquivo listado no `.gitignore`.
- ✅ Laboratório local, sem exposição à internet.
- ✅ Login padrão do Grafana mantido apenas por ser um ambiente local.
- ✅ Nenhum segredo versionado no repositório.

<details><summary><strong>🛠️ Troubleshooting</strong></summary>

| Problema | Causa | Solução |
|---|---|---|
| `docker start sre-app` deu "No such container" | `sre-app` era o nome da imagem; o container tinha nome aleatório | Criar com `--name` ou `container_name` no Compose |
| Só 2 containers após `docker compose up -d` | O bloco do Grafana não estava salvo no compose | Salvar o arquivo e conferir com `docker compose config --services` |
| Mensagens vermelhas "Erro simulado" no PowerShell | `Invoke-WebRequest` trata o HTTP 500 como erro | Usar try/catch no script |
| `failed to connect to the docker API (dockerDesktopLinuxEngine)` | Docker Desktop não está rodando | Abrir o Docker Desktop e testar com `docker info` |
| Erro de montagem (`not a directory`) após mover a pasta do projeto | Container criado com o caminho antigo | `docker compose down` e `docker compose up -d` na pasta nova |
| Prometheus sem Alertmanager ativo | A configuração só é lida quando o container inicia | `docker compose restart prometheus` (ou `up -d --force-recreate`) |
| `ERROR_RATE` ignorado | `app.py` ainda tinha a taxa 0.10 fixa no código | Ler a variável de ambiente no `app.py` e reconstruir com `up -d --build` |
| Alerta `HighErrorRate` resolveu sozinho sem corrigir o problema | Sem tráfego, a taxa de erro não tem dados | Gerar tráfego para verificar; manter também o alerta `ServiceDown` |

</details>

## 🧭 Próximos passos
- CI com GitHub Actions para validar as configurações com `promtool` e `amtool`.
- Alerta de "sem tráfego" ou sonda sintética.
- Alertas de burn rate com múltiplas janelas.
- Provisionar o Grafana como código.

## 📎 Link para o Post no LinkedIn
👉 [Acessar publicação]()

## 👤 Autor
**Victor Araujo Vital** · [LinkedIn](https://www.linkedin.com/in/victorvitall/)
