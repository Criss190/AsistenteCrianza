# Research and technical documentation

## Reading order

1. [Architecture and audit](architecture/01-auditoria.md)
2. [Requirements and use cases](architecture/02-requisitos-y-casos-de-uso.md)
3. [RAG pipeline and evaluation](flujo_completo_rag.md)
4. [Agent architecture](agente_avance3.md)

## Reproducibility and data stewardship

- The application ingests the local knowledge corpus from `base_conocimiento/`; `fuentes_originales/` contains original source files.
- Generated ChromaDB indexes are runtime artifacts. The stale index backup was removed from the current branch; build a fresh index using the documented workflow. The Git history is retained.
- Evaluation scripts, questions and recorded results are in [scripts_ragas](../scripts_ragas/). Historical results are separate from the application and must not be interpreted as clinical validation.
- Before redistribution, verify the permissions for original research/training materials, derived Markdown and evaluation logs. Do not commit real user conversations, personal data, secrets, or generated indexes. A clean checkout does not erase earlier Git history.
- This is an academic software prototype, not a clinical assessment or a substitute for professional guidance.

The separate [multimodal workshop](../taller_multimodal/README.md) is educational coursework, not part of the core RAG architecture.
