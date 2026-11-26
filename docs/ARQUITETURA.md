# Arquitetura implementada

```mermaid
flowchart LR
  T["Suítes de domínio"] --> D["Domínio puro · TypeScript"]
  I["Suítes de integração"] --> P["Adaptadores internos · persistência"]
  P --> M["Mapper e codec factual V1"]
  M --> D
  P --> C["Conexão dedicada · transação e tenant locais"]
  C --> DB[("PostgreSQL 16 · RLS e constraints")]
  R["Runner de migrations"] --> DB
  Q["Preflight de provisionamento · candidato"] --> DB
```

O monorepo usa npm workspaces. As quatro aplicações reservadas para web, API, processamento e exportação têm módulos de entrada vazios. O domínio e a persistência são os pacotes executáveis pelos testes. O preflight candidato lê catálogos do banco para avaliar um perfil no schema indicado.

## Do registro ao resultado factual

```mermaid
flowchart TD
  A["Marcações originais"] --> P["Projeção de fatos efetivos"]
  J["Inclusão ou desconsideração justificada"] --> P
  V["Versão de jornada vigente e plano civil"] --> L["Jornada lógica materializada"]
  L --> S["Associação explícita dos fatos à jornada"]
  P --> S
  S --> B["Pares completos e marcações sem par"]
  B --> T["Segundos observados, saldo conhecido e cobertura"]
  T --> G["Diagnóstico de tolerância com policy e correspondências explícitas"]
```

| Decisão | Problema resolvido e limite |
|---|---|
| Vigência com início inclusivo e fim exclusivo | Versões adjacentes podem trocar na data correta. Lacunas continuam observáveis. |
| Data civil e deslocamento de dia explícitos | Um turno pode terminar no dia seguinte. Os segundos medidos representam tempo civil nominal. |
| Objetos imutáveis e factories com verificação de identidade | Uma cópia estrutural pode perder a procedência que os consumidores exigem. O codec reconstrói por factories e restabelece referências compartilhadas. |
| Formato factual versionado e SHA-256 | Permitem conferir bytes e compatibilidade com o motor da versão. A autoridade da fonte depende de evidência adicional. O codec V1 cobre o envelope raw aprovado. |
| Unicidade lógica e confirmação transacional | A mesma declaração/revisão em um escopo identifica um manifest. Repetição idêntica pode ser reconciliada inclusive após perda da confirmação de commit. |
| Tenant local à transação e menor privilégio | O banco filtra linhas conforme o contexto confiado ao backend. A autenticação de quem escolhe o tenant é uma etapa futura. |
| PostgreSQL descartável em integração | Constraints, grants, locks, rollback e concorrência são exercitados pelo banco real. |
