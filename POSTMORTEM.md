# Postmortem: alta taxa de erro após deploy de configuração incorreta

**Data:** 2026-12-10
**Status:** Resolvido
**Severidade:** SEV3 (incidente simulado em ambiente de laboratório)
**Autor:** Victor Vital

## Resumo
Uma mudança de configuração definiu `ERROR_RATE=0.3` no `sre-app`, fazendo cerca de 30% das requisições falharem com HTTP 500. O alerta `HighErrorRate` disparou cerca de 3 minutos após o deploy e uma notificação chegou ao Discord. A mudança foi revertida cerca de 13 minutos após o deploy, e o serviço voltou a 0% de erros.

## Impacto
- Cerca de 30% das requisições para `/` falharam enquanto a configuração incorreta esteve ativa (cerca de 13 minutos).
- Meta do SLO: 99% das requisições com sucesso. Observado: cerca de 70%.
- Burn rate de cerca de 30x: nesse ritmo, o error budget de 30 dias acabaria em aproximadamente 1 dia.
- Nenhum usuário real foi afetado (ambiente de laboratório).

## Linha do tempo (horário local, 2026-12-10; `~` indica valor aproximado)
| Horário | Evento |
|---|---|
| 20:10 | Serviço saudável: 0% de erros, os dois alertas em `Inactive` |
| 20:15 | Deploy: `ERROR_RATE` alterado de `0.0` para `0.3` |
| ~20:16 | `HighErrorRate` entra em `Pending` |
| ~20:18 | `HighErrorRate` entra em `Firing`; notificação recebida no Discord |
| 20:28 | Rollback: `ERROR_RATE` volta para `0.0` |
| 20:29 | Taxa de erro no Grafana em 0%; teste de carga com 0 erros em 200 |

### Evidência
Dashboard do Grafana (à esquerda) e alertas do Prometheus (à direita) durante o incidente, com o `HighErrorRate` disparado.

![Dashboard e alertas durante o incidente](docs/incident-high-error-rate.png)

## Causa raiz
O valor incorreto foi publicado em uma única etapa, sem validação e sem rollout gradual. A aplicação lê `ERROR_RATE` de uma variável de ambiente, então o valor incorreto passou a valer imediatamente para todo o tráfego.

## Detecção
A regra `HighErrorRate` dispara quando mais de 1% das requisições retornam 5xx em uma janela de 5 minutos, de forma sustentada por 2 minutos. O Alertmanager entregou a notificação ao Discord. Tempo até a detecção: cerca de 3 minutos.

## Resolução
Rollback da configuração para `ERROR_RATE=0.0` com `docker compose up -d app`. A recuperação foi confirmada pelo dashboard do Grafana (0% de erros) e por um teste de carga (0 falhas em 200 requisições).

## Medições
| Métrica | Valor |
|---|---|
| Teste de carga durante o incidente | 236 falhas em 800 (29,5%) |
| Taxa de erro no Grafana | pico de cerca de 42%, na maior parte entre 22% e 37% |
| Tempo até a detecção (deploy até o alerta) | cerca de 3 minutos |
| Tempo até a mitigação (deploy até o rollback) | cerca de 13 minutos |
| Teste de carga após o rollback | 0 falhas em 200 |

## O que deu certo
- O alerta baseado no SLO detectou o problema em poucos minutos.
- A notificação no Discord funcionou de ponta a ponta (Prometheus, Alertmanager, Discord).
- O dashboard deixou fácil visualizar o impacto e a recuperação.
- O rollback foi um único comando.

## O que deu errado
- Não existia runbook, então a resposta dependeu de improviso.
- O alerta `HighErrorRate` se resolveu sozinho quando o tráfego parou, mesmo com a falha ainda presente. Um alerta de taxa de erro fica cego quando não há requisições.
- Os horários foram anotados à mão a partir das telas, então alguns são aproximados.

## Itens de ação
| Ação | Status |
|---|---|
| Escrever o `RUNBOOK.md` para `HighErrorRate` e `ServiceDown` | Planejado |
| Adicionar uma sonda sintética ou um alerta de "sem tráfego", para que o serviço seja verificado mesmo sem usuários | Planejado |
| Evoluir para alertas de burn rate com múltiplas janelas | Planejado |
| Atualizar o `SLO.md` (a aplicação não falha mais 10% por padrão) | Planejado |
| Adicionar um pipeline de CI que valide a configuração antes do deploy | Planejado |
