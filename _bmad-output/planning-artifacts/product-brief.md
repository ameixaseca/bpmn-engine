# Product Brief
Status: consolidado — v1.0
## Visão
Plataforma open source de orquestração BPMN 2.0, orientada a desempenho, escalabilidade, confiabilidade e eficiência. Motor próprio .NET, interfaces React, distribuição self-hosted primeiro, SaaS gerenciado posteriormente.
## Problema e valor
Desacoplar a coordenação de sistemas distribuídos da lógica de domínio, oferecendo estado durável, recuperação, rastreabilidade e integração com workers.
## Público
Desenvolvedores, arquitetos, engenheiros de plataforma e operações.
## Escopo
Engine: definições versionadas, instâncias, jobs, variáveis, eventos, timers, incidentes e recuperação. Modeler: edição, importação/exportação, validação e publicação BPMN. Operate: consulta, histórico, variáveis, incidentes e intervenções auditadas.
## MVP
Níveis BPMN 1 e 2, nó único, isolamento lógico multi-tenant, instalação self-hosted e benchmarks. SaaS gerenciado em etapa posterior (ADR-019/034). DMN, tarefas humanas, subprocessos, multi-instâncias, marketplace e process mining fora do MVP.
## Sucesso
Throughput, latência p50/p95/p99, CPU, memória, recuperação, integridade, instâncias ativas, adoção e facilidade de instalação. Metas quantitativas pendentes.
## Pendências
Apache 2.0, BDFL e open source + SaaS aprovados. Nome definitivo, preços e detalhes técnicos pendentes. MVP inclui administração, mappings e SDK .NET obrigatório (ADR-034).

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
