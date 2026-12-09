# Technical Research
Status: proposta para validação — v0.1
## Restrições
Motor próprio .NET, React, BPMN níveis 1 e 2, nó único, isolamento lógico, SaaS/self-hosted, equilíbrio de desempenho.
## Approved foundation and candidates
Approved: modular monolith, independent Engine Core, .NET 10 LTS, PostgreSQL, REST/gRPC, React/bpmn-js, incremental FEEL, OCI/Compose. Npgsql, Marten, EF Core, Channels, TypeScript and specific telemetry libraries remain candidates.
## Persistência
Event Sourcing is authoritative (ADR-002); materialized state is derived. Durable commit precedes success acknowledgment (ADR-004). Compare custom PostgreSQL event store and Marten in an approved POC; stream boundaries, snapshots and outbox remain open.
## Componentes
Engine Core, Definition Compiler, Command Dispatcher, Execution Scheduler, Job Manager, Timer Scheduler, Message Correlation, Variable Manager, Incident Manager, Persistence, Operational Read Model, Platform API e Worker SDK.
## Concorrência
Execution lanes por identidade de instância, serialização das transições de uma instância, paralelismo entre instâncias, backpressure e consistência persistente. Não manter transação durante trabalho externo. Correlação sem instância identificada exige fronteira própria.
## Jobs
Ativação em lote, tipo, lease, identificador de ativação, expiração, conclusão, falha, retry, cancelamento, incidentes. At-least-once aprovado, long polling no MVP; validar tenant e ativação vigente.
## Timers e mensagens
Timers persistidos, consultas indexadas, disparo protegido contra duplicidade. Buffer de mensagens persistente com TTL e deduplicação; definir atomicidade e múltiplas assinaturas.
## BPMN
XML seguro, validação sintática/estrutural/semântica, compilação imutável, expressões determinísticas e limitadas. Sem execução arbitrária de código. Avaliar licença bpmn-js.
## Multi-tenancy
Banco e esquema compartilhados aprovados, chaves compostas, RLS obrigatório, credenciais autorizadas, caches isolados, quotas e testes de acesso cruzado.
## Operação
Separar logicamente consultas de execução; métricas de throughput, latência, backlog, leases, timer lag, CPU, memória, GC e banco. Proteger dados sensíveis e evitar alta cardinalidade.
## Evolução
Nó único, otimização, separação de leitura, partições distribuídas, depois coordenação/failover. MVP sem alta disponibilidade do motor.
## POCs
See experimental-plan.md for the proposed risk-driven catalog; it supersedes the preliminary numbering for future review.
## Benchmarks
BM-001 start/end; 002 um job; 003 dez jobs sequenciais; 004 dez paralelos; 005 espera por mensagens; 006 timers; 007 retries; 008 reinício; 009 tenants; 010 consultas sob carga. Documentar hardware, durabilidade, payload e workers.
## ADRs previstos
Runtime, persistência, concorrência, durabilidade, jobs, tenants, expressões, representação BPMN, protocolos, leitura operacional, timers, mensagens, licença e distribuição.
## Referências
https://learn.microsoft.com/dotnet/core/extensions/channels
https://www.postgresql.org/docs/current/sql-select.html
https://www.postgresql.org/docs/current/ddl-rowsecurity.html
https://github.com/bpmn-io/bpmn-js
https://opentelemetry.io/
## Limitações
Nenhuma POC ou benchmark executado; 35 ADRs aprovados, detalhes e hipóteses aguardam validação.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
