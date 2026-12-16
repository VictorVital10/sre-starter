# Objetivo de Nível de Serviço (SLO)

## Serviço
`sre-app`: serviço web simples em Flask (rota `/`).

## SLI (Indicador de Nível de Serviço)
Proporção de requisições que não retornam status 5xx.

PromQL:

```
sum(rate(http_requests_total{status!~"5.."}[5m])) / sum(rate(http_requests_total[5m]))
```

## SLO (Objetivo de Nível de Serviço)
99% das requisições devem ter sucesso em uma janela de 30 dias.

## Error budget
1% das requisições pode falhar, o que equivale a cerca de 7h12min de falha total a cada 30 dias.

## Comportamento atual
Por padrão a aplicação está saudável: a taxa de erro é definida pela variável de ambiente `ERROR_RATE`, cujo padrão é `0.0` (sem erros). Para simular incidentes, basta aumentar essa variável. Por exemplo, `ERROR_RATE=0.3` faz 30% das requisições falharem, o que corresponde a um burn rate de 30x (30% dividido pelo budget de 1%). Nesse ritmo, o error budget de 30 dias acabaria em cerca de 1 dia. Veja o `POSTMORTEM.md` para um incidente simulado com esse valor.

## Ação quando o budget está sendo consumido
Alertar, investigar com o dashboard do Grafana e mitigar (rollback ou correção) seguindo o runbook.
