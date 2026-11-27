# Validação técnica — 26/11/2026

Resultados da validação local do checkout candidato `c2263c3`, que incluía prova adicional de provisionamento em PR Draft; referência integrada `26806af`. Não repeti a execução para preparar esta apresentação.

Ambiente: Windows, PowerShell, Node 24.19.0, npm 11.17.0, TypeScript 6.0.3, Vitest 5.0.3, ESLint 10.12.0, Prettier 3.9.9, pg 8.23.1, PostgreSQL 16.16 descartável.

| Execução | Aprovados | Falhas / não executados |
| --- | ---: | --- |
| `npm run check` | 1.153 | 1 timeout; verificações estáticas passaram |
| `npm test` (repetição integral) | 1.154 | 0 |
| PostgreSQL padrão, primeira rodada | 274 | 1 timeout |
| PostgreSQL padrão, segunda rodada | 225 | 50 não executados após falha de preparação |
| PostgreSQL sem paralelismo entre arquivos | 275 | 0 |

O timeout da suíte principal e o timeout do runner SQL passaram em execuções isoladas. A segunda rodada SQL padrão apresentou colisão na criação de role compartilhada, compatível com disputa de fixtures; não identifiquei efeito operacional comprovado. O comando `npm run test:postgres -- --no-file-parallelism` alterou apenas o agendamento entre arquivos, sem aumentar timeouts. Os casos com múltiplas conexões continuaram exercitando o banco real.

O relatório da auditoria registra, separadamente, o CI histórico da main integrada: 1.147 testes principais e 222 PostgreSQL. Não somar reexecuções ou testes isolados à dimensão das suítes. Não há script de build de distribuição; `git diff --check` passou.

[Extrato sanitizado](../assets/validacao.txt)
