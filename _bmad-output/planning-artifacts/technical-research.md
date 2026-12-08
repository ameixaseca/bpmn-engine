# Technical Research
Status: proposta para validação — v0.1
## Restrições
Motor próprio .NET, React, BPMN níveis 1 e 2, nó único, isolamento lógico, SaaS/self-hosted, equilíbrio de desempenho.
## Recomendações não aprovadas
Monólito modular, .NET 10, PostgreSQL, Npgsql, SQL explícito no caminho crítico, EF Core administrativo, Channels limitados, REST/gRPC, React/TypeScript/bpmn-js, FEEL incremental, OpenTelemetry, Docker Compose sem broker obrigatório.
## Persistência
Comparar transacional convencional, Event Sourcing, log de comandos e híbrida. Recomenda-se estado atual como fonte de verdade, journal e outbox transacionais quando aplicáveis. Comandos assíncronos aceitos devem ser persistidos antes do ACK; filas em memória não são duráveis.
## Componentes
Engine Core, Definition Compiler, Command Dispatcher, Execution Scheduler, Job Manager, Timer Scheduler, Message Correlation, Variable Manager, Incident Manager, Persistence, Operational Read Model, Platform API e Worker SDK.
## Concorrência
Execution lanes por identidade de instância, serialização das transições de uma instância, paralelismo entre instâncias, backpressure e consistência persistente. Não manter transação durante trabalho externo. Correlação sem instância identificada exige fronteira própria.
## Jobs
Ativação em lote, tipo, lease, identificador de ativação, expiração, conclusão, falha, retry, cancelamento, incidentes. At-least-once proposto; validar tenant e ativação vigente.
## Timers e mensagens
Timers persistidos, consultas indexadas, disparo protegido contra duplicidade. Buffer de mensagens persistente com TTL e deduplicação; definir atomicidade e múltiplas assinaturas.
## BPMN
XML seguro, validação sintática/estrutural/semântica, compilação imutável, expressões determinísticas e limitadas. Sem execução arbitrária de código. Avaliar licença bpmn-js.
## Multi-tenancy
Banco e esquema compartilhados como hipótese, chaves compostas, RLS adicional, credenciais autorizadas, caches isolados, quotas e testes de acesso cruzado.
## Operação
Separar logicamente consultas de execução; métricas de throughput, latência, backlog, leases, timer lag, CPU, memória, GC e banco. Proteger dados sensíveis e evitar alta cardinalidade.
## Evolução
Nó único, otimização, separação de leitura, partições distribuídas, depois coordenação/failover. MVP sem alta disponibilidade do motor.
## POCs
POC-001 motor fundamental; 002 persistência e recuperação; 003 concorrência; 004 leasing; 005 carga; 006 timers/mensagens; 007 isolamento; 008 modelador; 009 REST/gRPC.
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
Nenhuma POC ou benchmark executado; decisões técnicas aguardam validação.
