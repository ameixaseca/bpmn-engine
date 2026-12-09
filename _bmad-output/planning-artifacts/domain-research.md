# Domain Research
Status: diretrizes consolidadas — v1.0
## Decisões aprovadas
DD-001 motor próprio .NET; DD-002 Apache 2.0 (ADR-013); DD-003 BPMN padrão sem compatibilidade obrigatória com APIs Camunda; DD-004 níveis 1 e 2; DD-005 nó único preparado para distribuição; DD-006 isolamento lógico desde MVP; DD-007 equilíbrio throughput, latência e eficiência.
## Domínio
Process Definition versionada, Process Instance vinculada à versão, Element Instance identificando cada ocorrência, Job com lease e ativação, Worker externo, Variable Scope, Incident, Event Subscription, Timer, Tenant, Command e Event.
## BPMN MVP
None Start/End, Sequence Flow, Service Task, Exclusive Gateway, condições e fluxo padrão; Parallel Gateway, Intermediate Timer/Message Catch, Message Start, Timer Boundary, Error End e Error Boundary. Rejeitar elementos não suportados antes da publicação. Input/output mappings obrigatórios; sem subprocessos ou multi-instance (ADR-034).
## Invariantes
INV-001 versão fixa por instância; INV-002 identidade por ocorrência; INV-003 job vinculado ao contexto; INV-004 conclusão duplicada não progride duas vezes; INV-005 instância concluída sem trabalho ativo; INV-006 sincronização paralela correta; INV-007 ativação expirada não sobrescreve nova; INV-008 estado confirmado recuperável; INV-009 isolamento tenant; INV-010 validação prévia; INV-011 incidente investigável; INV-012 intervenção autorizada e auditada.
## Semântica — diretrizes aprovadas e detalhes pendentes
Estado durável, concorrência entre instâncias, atomicidade de transições, entrega at-least-once, idempotência externa, sem promessa exactly-once de efeitos externos. Espera e incidentes não necessariamente alteram estado global. Jobs disponíveis, ativados, aguardando retry, concluídos, esgotados ou cancelados.
## Cenários críticos
Falha de worker antes/depois de efeito externo, crash do motor, conclusão duplicada, mensagens antecipadas ou duplicadas, timer vencido durante indisponibilidade, variáveis concorrentes, nova versão, cancelamento concorrente, noisy neighbor, falha de armazenamento e consultas sob carga.
## Referências
https://www.omg.org/spec/BPMN/2.0.2/
https://docs.camunda.io/
https://docs.temporal.io/

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
