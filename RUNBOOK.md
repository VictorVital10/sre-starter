# Runbook: sre-app

## Visão geral
O `sre-app` é um serviço Flask monitorado pelo Prometheus, com alertas enviados ao Discord pelo Alertmanager.

| Ferramenta | Endereço |
|---|---|
| Serviço | http://localhost:5000 (`/`, `/health`, `/metrics`) |
| Prometheus (alertas) | http://localhost:9090/alerts |
| Alertmanager | http://localhost:9093 |
| Grafana (dashboard "SRE Golden Signals") | http://localhost:3000 |

SLO: 99% das requisições com sucesso em 30 dias (veja o `SLO.md`).

---

## Alerta: ServiceDown (critical)
**Significado:** o Prometheus não consegue coletar as métricas do `sre-app` há mais de 1 minuto. O serviço provavelmente está fora do ar.

**Impacto:** todos os usuários são afetados.

### Diagnosticar
1. Verifique os containers:
   ```
   docker compose ps
   ```
   O `sre-app` aparece como `Up`?
2. Leia os logs mais recentes:
   ```
   docker compose logs app --tail 50
   ```
3. Teste o serviço diretamente:
   ```powershell
   Invoke-WebRequest -Uri http://localhost:5000/health -UseBasicParsing
   ```
   Um serviço saudável responde `ok`.

### Mitigar
- Container parado ou ausente: `docker compose up -d app`
- Container rodando, mas sem responder: `docker compose restart app`
- Uma mudança recente quebrou o serviço: reverta a mudança (veja abaixo) e recrie com `docker compose up -d --build app`

### Verificar
- `docker compose ps` mostra o `sre-app` como `Up`.
- O target aparece como UP no Prometheus (Status > Target health).
- O Discord recebe a mensagem `[RESOLVED]`.

---

## Alerta: HighErrorRate (warning)
**Significado:** mais de 1% das requisições retornaram erro 5xx nos últimos 5 minutos, de forma sustentada por 2 minutos. O SLO está sendo violado e o error budget está sendo consumido.

**Impacto:** parte dos usuários recebe erros. Estime o burn rate: taxa de erro dividida por 1%. Por exemplo, 30% de erros corresponde a um burn rate de 30x.

### Diagnosticar
1. No Grafana, verifique o painel **Error rate (%)**: qual é o valor e quando começou?
2. Pergunte: o que mudou logo antes de começar? Veja as mudanças recentes:
   ```
   git log --oneline -5
   ```
3. Verifique a taxa de erro configurada no container em execução:
   ```
   docker compose exec app printenv ERROR_RATE
   ```
   Um valor acima de `0.0` significa que o serviço está configurado para falhar de propósito.
4. Leia os logs da aplicação:
   ```
   docker compose logs app --tail 50
   ```
5. Verifique os outros painéis: o tráfego ou a latência também mudaram?

### Mitigar
Primeiro reverta a mudança mais recente. Investigue a causa raiz depois.
- Se a causa for o `ERROR_RATE`: volte o valor para `0.0` no `docker-compose.yml` e rode:
  ```
  docker compose up -d app
  ```
- Se a causa for uma mudança de código: reverta o commit, reconstrua e publique novamente:
  ```
  docker compose up -d --build app
  ```

### Verificar
1. Gere tráfego e conte as falhas:
   ```powershell
   $erros = 0
   1..100 | ForEach-Object { try { Invoke-WebRequest -Uri http://localhost:5000 -UseBasicParsing | Out-Null } catch { $erros++ }; Start-Sleep -Milliseconds 200 }
   Write-Host "Erros: $erros de 100"
   ```
2. O painel de taxa de erro do Grafana volta para cerca de 0%.
3. O alerta volta para `Inactive` no Prometheus.

**Atenção:** este alerta precisa de tráfego para funcionar. Sem requisições, a taxa de erro fica sem dados e o alerta se resolve sozinho, mesmo com a falha ainda presente. Não confie em um estado `Inactive` sem tráfego recente: rode a verificação acima.

---

## Após qualquer incidente
1. Registre a linha do tempo (início, detecção, mitigação, recuperação).
2. Escreva um postmortem blameless (veja o `POSTMORTEM.md`).
3. Crie itens de ação para evitar a repetição e atualize este runbook.

## Comandos úteis
| Comando | Finalidade |
|---|---|
| `docker compose ps` | Status de todos os serviços |
| `docker compose logs <service> --tail 50` | Logs mais recentes de um serviço |
| `docker compose up -d <service>` | Recriar um serviço após mudança de configuração |
| `docker compose restart <service>` | Reiniciar um serviço |
| `docker compose exec app printenv ERROR_RATE` | Mostrar a taxa de erro configurada |
