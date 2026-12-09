# Market Research
Status: exploratório — v0.1
## Concorrência
Camunda 8: BPMN distribuído e ferramentas operacionais, restrições de licença de produção. Flowable: BPMN transacional open source. Temporal: execução durável code-first. Elsa: .NET, extensibilidade e iniciativas BPMN. Conductor: coordenação de tarefas distribuídas.
## Posicionamento
BPMN nativo, motor .NET aberto, benchmarks reproduzíveis, eficiência, instalação simples, experiência integrada. Desempenho superior ainda não demonstrado.
## Licenciamento
Apache 2.0 aprovado (ADR-013); governança BDFL (ADR-018). MIT e AGPL foram alternativas históricas. Licenças open source não impedem SaaS concorrente.
## Distribuição e sustentabilidade
Self-hosted aberto primeiro, SaaS gerenciado depois (ADR-019); hipóteses de receita: capacidade, volume, suporte, SLA, ambientes dedicados. SDK .NET, contratos independentes de linguagem, exemplos e matriz BPMN pública.
## Validação
Entrevistar potenciais usuários, testar modelos reais, avaliar adoção, custo e disposição de pagamento. Riscos: concorrentes maduros, ausência de comunidade e benchmarks, cobertura BPMN limitada e manutenção.
## Referências
https://www.flowable.com/open-source
https://temporal.io/
https://github.com/elsa-workflows/elsa-core
https://github.com/conductor-oss/conductor
https://www.apache.org/licenses/LICENSE-2.0
## Limitações
Sem entrevistas, dimensionamento de mercado, auditoria jurídica ou benchmarks.

## Reconciliation note — 2026-12-09
Strategic decisions are accepted in [ADR register](../decisions/adr-register.md). Unapproved detailed designs remain candidates; see [open decisions](open-decisions.md). No implementation authorized.
