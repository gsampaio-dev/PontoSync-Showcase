![PontoSync — motor de processamento de jornadas](assets/banner.svg)

# PontoSync

**Motor de processamento de registros de ponto e jornadas, com rastreabilidade dos fatos e tratamento explícito de inconsistências.**

Projeto em desenvolvimento, direcionado a rotinas de departamento pessoal e escritórios contábeis. O foco atual é a fundação do domínio e a persistência factual — não uma aplicação de folha de pagamento pronta para uso.

`TypeScript` · `Node.js` · `PostgreSQL` · `Vitest` · `GitHub Actions`

## O problema

Uma marcação ausente não deve produzir um horário inventado. O PontoSync separa registros originais, ajustes justificados e resultados calculados, mantendo a origem das informações e a incompletude visível para revisão.

## Demonstração: três marcações, uma pendência

![Representação de resultado real do motor](assets/demonstracao.svg)

Com uma jornada planejada das 08h às 16h e marcações sintéticas às 08h, 12h e 13h, o motor retornou um par completo, 14.400 segundos de tempo conhecido e uma marcação sem par. O resultado indica cobertura parcial (`PARTIALLY_PAIRED`). O saldo conhecido de −4h não representa uma conclusão de falta do funcionário.

| Cenário sintético | Resultado observado |
| --- | --- |
| Jornada 08h–16h, marcações 08h e 17h | 9h observadas; saldo civil +1h, sem classificação legal de hora extra |
| Marcações 08h, 12h e 13h | 4h conhecidas; uma pendência; cobertura parcial |
| Jornada das 22h às 05h, atravessando o mês | 7h observadas; saldo zero |
| Ajuste justificado de marcações | Registros originais preservados; par efetivo de 8h |

Os quatro exemplos foram executados duas vezes com resultados idênticos pelo agente responsável pela auditoria. Consulte as [entradas](exemplos/entradas.json), [saídas](exemplos/saidas.json) e [explicação dos cenários](docs/DEMONSTRACAO.md). O motor permanece em repositório privado; este showcase não contém um executável público.

## Arquitetura

```mermaid
flowchart LR
  F[Marcações originais] --> P[Projeção de fatos]
  A[Ajustes justificados] --> P
  J[Jornada versionada] --> M[Associação à jornada]
  P --> M
  M --> B[Pareamento e saldo civil]
  B --> D[Diagnósticos e cobertura]
  D --> E[Resultados factuais]
```

O monorepo separa domínio puro em TypeScript e adaptadores internos de persistência. A integração SQL usa PostgreSQL 16, transações, constraints e segurança por linha (RLS). As aplicações web, API, processamento e exportação ainda são estruturas reservadas, sem fluxos operacionais implementados.

[Arquitetura e decisões técnicas](docs/ARQUITETURA.md)

## Capacidades implementadas

| Área | Capacidade |
| --- | --- |
| Domínio | Registros originais imutáveis e ajustes justificados |
| Jornadas | Configurações versionadas, vigências e escopo por organização, empresa e funcionário |
| Tempo civil | Associação lógica, pareamento, saldo bruto e cobertura parcial |
| Diagnósticos | Avaliação de tolerância e outros diagnósticos sob políticas explícitas |
| Persistência | Leitura e escrita factual internas, formato versionado, integridade por SHA-256 e transações |
| Isolamento | RLS, privilégios e contexto de tenant exercitados em testes de integração |

A existência de mecanismos de isolamento não equivale à autenticação produtiva ou certificação de segurança. A classificação legal completa, o fechamento operacional e o produto web não estão demonstrados aqui.

## Validação técnica

Auditoria local de 26/11/2026 no checkout candidato `c2263c3` (PR ainda em revisão à época). A referência integrada era `26806af`.

| Verificação | Resultado |
| --- | --- |
| Suíte principal, repetição integral | **1.154/1.154 aprovados** em 49 arquivos |
| Integração PostgreSQL, arquivos em sequência | **275/275 aprovados** em 7 arquivos |
| Typecheck, lint e formatação | Aprovados |
| Build de distribuição | Não disponível nesta etapa |

A primeira rodada da suíte principal teve um timeout. As duas rodadas SQL padrão também falharam: um timeout e uma colisão de inicialização de role de teste. A execução SQL sequencial passou com os timeouts originais. Os números acima referem-se ao checkout candidato, não à main integrada.

[Relatório de validação](docs/VALIDACAO.md) · [Extrato de terminal sanitizado](assets/validacao.txt)

## Estado do projeto

- Fundação do domínio implementada; Fase 6 com encerramento técnico restrito.
- Fase 7 (persistência): parcialmente integrada.
- Próximas etapas: concluir persistência e revisão de segurança, identidade e autorização, ingestão operacional, processamento em lote e interface web.

[Roadmap resumido](docs/ROADMAP.md)

## Tecnologias

TypeScript estrito, Node.js, npm workspaces, PostgreSQL 16, pg, Vitest, ESLint, Prettier, Git e GitHub Actions.

---

**Sobre este repositório:** apresentação técnica do PontoSync, com documentação de alto nível e dados exclusivamente sintéticos. O código original, os dados empresariais e a infraestrutura interna permanecem privados. Não representa um sistema homologado, disponibilizado em produção ou certificado para cálculos trabalhistas.
