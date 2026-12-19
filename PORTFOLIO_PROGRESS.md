# Portfolio progress | Acompanhamento do portfólio

**Ciclo inicial, 18/12/2026 (horário de Brasília).** Registro de projetos educacionais e experimentais com desenvolvimento assistido por IA, dados sintéticos e testes reproduzíveis. Não representam produtos de produção, clientes reais, competências independentes comprovadas ou resultados comerciais.

## Resultado verificado

- **20/20 projetos** publicados (19 repositórios novos, 1 repositório inicialmente vazio já existente).
- **306 testes de aplicação** aprovados localmente, sem falhas na última bateria local; contagem por suíte, não soma de execuções duplicadas.
- **20/20 pipelines GitHub Actions com última execução bem-sucedida** no commit indicado. O Evidence Ledger teve uma falha anterior específica do Windows, corrigida por fechamento explícito de conexões SQLite nos testes; a nova execução passou.
- 311 arquivos fonte, testes, exemplos, documentação, configuração e licenças publicados nos projetos (contagem de blobs do Git; não inclui README do perfil ou este arquivo).
- Todos os projetos incluem README, AI_USAGE.md, INTERVIEW_GUIDE.md, licença, segurança, testes e CI. Docker/configuração está disponível quando apropriado; não se afirma que containers, navegadores, ambiente produtivo ou auditoria de segurança independente foram testados.
- 5 issues reais de aprofundamento; sem PRs ou releases sem necessidade técnica. As entregas são MVPs e não versões 1.0 de produção.
- Nenhum histórico existente foi reescrito, excluído ou fabricado. Sem contratação de serviços pagos.

## Inventário dos 20 projetos

A ordem privilegia os cinco projetos principais e depois as propostas do relatório estratégico. O CI corresponde à última execução observada do commit.

| # | Projeto | Status | Testes locais | CI remoto | Commit atual | Recursos principais |
|---:|---|---|---:|---|---|---|
| 1 | [API Incident Lab](https://github.com/Rafaelvsmarques/api-incident-lab) | MVP publicado | 15/15 | [Sucesso](https://github.com/Rafaelvsmarques/api-incident-lab/actions/runs/50430572261) | [`761e4f4a420d`](https://github.com/Rafaelvsmarques/api-incident-lab/commit/761e4f4a420d724b85d28fd6a87b14edf9a68ab5) | Diagnóstico de APIs HTTP, autenticação de lab, timeout, retry, rate limit, métricas, logs e relatório. |
| 2 | [SupportOps AI](https://github.com/Rafaelvsmarques/supportops-ai) | MVP publicado | 21/21 | [Sucesso](https://github.com/Rafaelvsmarques/supportops-ai/actions/runs/50430624318) | [`f7e7d11a0776`](https://github.com/Rafaelvsmarques/supportops-ai/commit/f7e7d11a0776903fece906190750d302c3034a35) | Triagem e priorização, base de conhecimento, recuperação lexical com fontes, SLA, revisão humana, histórico e API. |
| 3 | [Evidence Ledger](https://github.com/Rafaelvsmarques/evidence-ledger) | MVP publicado | 15/15 | [Sucesso](https://github.com/Rafaelvsmarques/evidence-ledger/actions/runs/50430747344) | [`c29334471ce8`](https://github.com/Rafaelvsmarques/evidence-ledger/commit/c29334471ce8861739009bc6e0b96327bcfde635) | SHA-256, cadeia de custódia, autenticação por papéis, auditoria encadeada e relatório. |
| 4 | [DocFlow](https://github.com/Rafaelvsmarques/docflow) | MVP publicado | 16/16 | [Sucesso](https://github.com/Rafaelvsmarques/docflow/actions/runs/50430615016) | [`8d46b6c2878f`](https://github.com/Rafaelvsmarques/docflow/commit/8d46b6c2878fe7c90be957ed86d90d9784b55e41) | Extração e classificação por regras, TXT/MD/CSV, PDF via Poppler e imagem via OCR Tesseract opcional, validação e revisão. |
| 5 | [InfraWatch](https://github.com/Rafaelvsmarques/infrawatch) | MVP publicado | 16/16 | [Sucesso](https://github.com/Rafaelvsmarques/infrawatch/actions/runs/50430614207) | [`ce9d34ad19b0`](https://github.com/Rafaelvsmarques/infrawatch/commit/ce9d34ad19b0d50fb18e54003e8bedfffadc2374) | Monitoramento TCP local, incidentes, métricas, painel, histórico, exportação e formato Prometheus. |
| 6 | [RestoreProof](https://github.com/Rafaelvsmarques/restoreproof) | MVP publicado | 17/17 | [Sucesso](https://github.com/Rafaelvsmarques/restoreproof/actions/runs/50430598453) | [`be41a23d0a71`](https://github.com/Rafaelvsmarques/restoreproof/commit/be41a23d0a711bc98ea7496e7a9ab5b5ea4f1ecd) | Backup isolado, manifesto SHA-256, verificação e restauração sem sobrescrita. |
| 7 | [Grounded KB](https://github.com/Rafaelvsmarques/grounded-kb) | MVP publicado | 12/12 | [Sucesso](https://github.com/Rafaelvsmarques/grounded-kb/actions/runs/50431116331) | [`6fcf60387b8f`](https://github.com/Rafaelvsmarques/grounded-kb/commit/6fcf60387b8fd4938e236b95dc0742dd8849844f) | BM25 vs TF-IDF esparso por cosseno, fontes, abstenção, benchmark sintético. |
| 8 | [Webhook Reliable](https://github.com/Rafaelvsmarques/webhook-reliable) | MVP publicado | 17/17 | [Sucesso](https://github.com/Rafaelvsmarques/webhook-reliable/actions/runs/50431145676) | [`b3868ff04d96`](https://github.com/Rafaelvsmarques/webhook-reliable/commit/b3868ff04d96e442d4e609253bd6664cbb39bff3) | HMAC, idempotência, fila persistente, retry, dead-letter, dashboard e cliente. |
| 9 | [SOC Triage](https://github.com/Rafaelvsmarques/soc-triage) | MVP publicado | 13/13 | [Sucesso](https://github.com/Rafaelvsmarques/soc-triage/actions/runs/50431138135) | [`9d9de851c886`](https://github.com/Rafaelvsmarques/soc-triage/commit/9d9de851c886d05db75e926556dd9c18fdd689e3) | Logs sintéticos, normalização, dedupe, regras de alertas e revisão humana. |
| 10 | [Patch Priority](https://github.com/Rafaelvsmarques/patch-priority) | MVP publicado | 16/16 | [Sucesso](https://github.com/Rafaelvsmarques/patch-priority/actions/runs/50431123122) | [`45600892f325`](https://github.com/Rafaelvsmarques/patch-priority/commit/45600892f3256e3c822d05bcea06bb7298e6cd03) | Inventário e advisories mock, matching de versões, classificação explicável e CSV/JSON. |
| 11 | [Artifact Timeline](https://github.com/Rafaelvsmarques/artifact-timeline) | MVP publicado | 15/15 | [Sucesso](https://github.com/Rafaelvsmarques/artifact-timeline/actions/runs/50431153871) | [`1d1b1d0f9cb1`](https://github.com/Rafaelvsmarques/artifact-timeline/commit/1d1b1d0f9cb1e782b88fa2d88091954991b83e14) | CSV e SQLite estático somente leitura, UTC, dedupe e proveniência. |
| 12 | [Media Integrity](https://github.com/Rafaelvsmarques/media-integrity) | MVP publicado | 11/11 | [Sucesso](https://github.com/Rafaelvsmarques/media-integrity/actions/runs/50431154791) | [`04d9225b23ca`](https://github.com/Rafaelvsmarques/media-integrity/commit/04d9225b23caca6f042f49f09e71127a61476e13) | Hash incremental e ffprobe local opcional, WAV sintético, exportação JSON. |
| 13 | [Agent Guardrails](https://github.com/Rafaelvsmarques/agent-guardrails) | MVP publicado | 18/18 | [Sucesso](https://github.com/Rafaelvsmarques/agent-guardrails/actions/runs/50431397710) | [`3e0c247cf782`](https://github.com/Rafaelvsmarques/agent-guardrails/commit/3e0c247cf7827f7fc6400a30463e103390482a15) | Allowlist tipada, aprovação individual por digest/expiração, logs, ferramentas mock. |
| 14 | [Service Analytics](https://github.com/Rafaelvsmarques/service-analytics) | MVP publicado | 19/19 | [Sucesso](https://github.com/Rafaelvsmarques/service-analytics/actions/runs/50431417998) | [`23f6e246dae5`](https://github.com/Rafaelvsmarques/service-analytics/commit/23f6e246dae59ab05b4bdf85c4d1d65a8f64ba93) | ETL de tickets sintéticos, SLA, MTTR, backlog, tendências e exportação. |
| 15 | [Requirements Trace](https://github.com/Rafaelvsmarques/requirements-trace) | MVP publicado | 13/13 | [Sucesso](https://github.com/Rafaelvsmarques/requirements-trace/actions/runs/50431411864) | [`1475c40b2708`](https://github.com/Rafaelvsmarques/requirements-trace/commit/1475c40b2708c81cc4c81dc69223d438c8a24a74) | Requisitos versionados, critérios Given/When/Then, vínculos testes, histórico e matriz. |
| 16 | [Reconcile Desk](https://github.com/Rafaelvsmarques/reconcile-desk) | MVP publicado | 12/12 | [Sucesso](https://github.com/Rafaelvsmarques/reconcile-desk/actions/runs/50431399455) | [`bd9c76db7091`](https://github.com/Rafaelvsmarques/reconcile-desk/commit/bd9c76db7091c7fa3cb437956208eab470d666a5) | CSV, Decimal, correspondência exata, divergências e revisão, CSV/JSON. |
| 17 | [DataJud Insights](https://github.com/Rafaelvsmarques/datajud-insights) | MVP publicado | 15/15 | [Sucesso](https://github.com/Rafaelvsmarques/datajud-insights/actions/runs/50431571913) | [`30961659248e`](https://github.com/Rafaelvsmarques/datajud-insights/commit/30961659248ef96cf8f1ce62af68bbfe2ed7f086) | Fixture sintética em formato de resposta, qualidade de dados, dedupe e agregações, HTML/CSV/JSON. |
| 18 | [Signature Inspector](https://github.com/Rafaelvsmarques/signature-inspector) | MVP publicado | 11/11 | [Sucesso](https://github.com/Rafaelvsmarques/signature-inspector/actions/runs/50431430719) | [`68b795f273c7`](https://github.com/Rafaelvsmarques/signature-inspector/commit/68b795f273c71a7759ae52bc2e40ddcb4796e739) | Scanner estrutural de PDF fictício, ByteRange, hashes integrais e dos intervalos. |
| 19 | [Helpdesk Academy](https://github.com/Rafaelvsmarques/helpdesk-academy) | MVP publicado | 15/15 | [Sucesso](https://github.com/Rafaelvsmarques/helpdesk-academy/actions/runs/50431587288) | [`298440740502`](https://github.com/Rafaelvsmarques/helpdesk-academy/commit/2984407405026a84c99fbf7dbd2104cbbf3326e7) | Cinco casos fictícios N1/N2, dicas, explicações e rubrica determinística. |
| 20 | [CRM Signal](https://github.com/Rafaelvsmarques/crm-signal) | MVP publicado | 19/19 | [Sucesso](https://github.com/Rafaelvsmarques/crm-signal/actions/runs/50431581364) | [`4fcc14aac3cf`](https://github.com/Rafaelvsmarques/crm-signal/commit/4fcc14aac3cfe4bb0098bcbdb156ce6cecbae8c2) | ETL de leads fictícios, dedupe, funil, coortes e exportação agregada. |

## Evidências e limitações específicas

### API Incident Lab
- Commit inicial de implementação: [`761e4f4a420d724b85d28fd6a87b14edf9a68ab5`](https://github.com/Rafaelvsmarques/api-incident-lab/commit/761e4f4a420d724b85d28fd6a87b14edf9a68ab5).
- Inicialização do repositório/README: [`1fac0a303f72081752c5d5500bdf71fb29dfb549`](https://github.com/Rafaelvsmarques/api-incident-lab/commit/1fac0a303f72081752c5d5500bdf71fb29dfb549).
- Aplicação: Diagnóstico de APIs HTTP, autenticação de lab, timeout, retry, rate limit, métricas, logs e relatório.
- Cargos/áreas relacionados: Suporte técnico, integrações, backend.
- Limitações: Sem autenticação de produção; browser E2E pendente.
- Próxima ação: [issue de melhoria](https://github.com/Rafaelvsmarques/api-incident-lab/issues/1)

### SupportOps AI
- Commit inicial de implementação: [`f7e7d11a0776903fece906190750d302c3034a35`](https://github.com/Rafaelvsmarques/supportops-ai/commit/f7e7d11a0776903fece906190750d302c3034a35).
- Inicialização do repositório/README: [`7912ec2a2a7ca6eacbe758c516439e052784dbb3`](https://github.com/Rafaelvsmarques/supportops-ai/commit/7912ec2a2a7ca6eacbe758c516439e052784dbb3).
- Aplicação: Triagem e priorização, base de conhecimento, recuperação lexical com fontes, SLA, revisão humana, histórico e API.
- Cargos/áreas relacionados: Service desk, automação, IA aplicada.
- Limitações: Resposta extrativa determinística, não LLM/RAG generativo; segurança e UX produtiva pendentes.
- Próxima ação: [issue de melhoria](https://github.com/Rafaelvsmarques/supportops-ai/issues/1)

### Evidence Ledger
- Commit inicial de implementação: [`36d93d1acae4a3395413b91d3605498083257749`](https://github.com/Rafaelvsmarques/evidence-ledger/commit/36d93d1acae4a3395413b91d3605498083257749).
- Inicialização do repositório/README: [`32ca5dd0093ebb9f9ea5c5552c9b678087b19264`](https://github.com/Rafaelvsmarques/evidence-ledger/commit/32ca5dd0093ebb9f9ea5c5552c9b678087b19264).
- Commit de correção dos testes Windows: [`c29334471ce8861739009bc6e0b96327bcfde635`](https://github.com/Rafaelvsmarques/evidence-ledger/commit/c29334471ce8861739009bc6e0b96327bcfde635).
- Aplicação: SHA-256, cadeia de custódia, autenticação por papéis, auditoria encadeada e relatório.
- Cargos/áreas relacionados: Forense digital, segurança e auditoria.
- Limitações: Sem âncora independente, criptografia em repouso ou garantia de admissibilidade.
- Próxima ação: [issue de melhoria](https://github.com/Rafaelvsmarques/evidence-ledger/issues/1)

### DocFlow
- Commit inicial de implementação: [`8d46b6c2878fe7c90be957ed86d90d9784b55e41`](https://github.com/Rafaelvsmarques/docflow/commit/8d46b6c2878fe7c90be957ed86d90d9784b55e41).
- Inicialização do repositório/README: [`773ceca08d3ff50d0b271c5ceec6cff56b42fc02`](https://github.com/Rafaelvsmarques/docflow/commit/773ceca08d3ff50d0b271c5ceec6cff56b42fc02).
- Aplicação: Extração e classificação por regras, TXT/MD/CSV, PDF via Poppler e imagem via OCR Tesseract opcional, validação e revisão.
- Cargos/áreas relacionados: Automação documental, operações, requisitos.
- Limitações: Sem autenticação multiusuário ou isolamento de parser; OCR limitado.
- Próxima ação: [issue de melhoria](https://github.com/Rafaelvsmarques/docflow/issues/1)

### InfraWatch
- Commit inicial de implementação: [`ce9d34ad19b0d50fb18e54003e8bedfffadc2374`](https://github.com/Rafaelvsmarques/infrawatch/commit/ce9d34ad19b0d50fb18e54003e8bedfffadc2374).
- Inicialização do repositório/README: [`a2e0afa1744d8f0945b76267a471f91d5baf689c`](https://github.com/Rafaelvsmarques/infrawatch/commit/a2e0afa1744d8f0945b76267a471f91d5baf689c).
- Aplicação: Monitoramento TCP local, incidentes, métricas, painel, histórico, exportação e formato Prometheus.
- Cargos/áreas relacionados: Infraestrutura, suporte, observabilidade.
- Limitações: Sem autenticação de produção ou validação de integração Prometheus externa.
- Próxima ação: [issue de melhoria](https://github.com/Rafaelvsmarques/infrawatch/issues/1)

### RestoreProof
- Commit inicial de implementação: [`be41a23d0a711bc98ea7496e7a9ab5b5ea4f1ecd`](https://github.com/Rafaelvsmarques/restoreproof/commit/be41a23d0a711bc98ea7496e7a9ab5b5ea4f1ecd).
- Inicialização do repositório/README: [`dca152d79a6278ee01d71cd9a608e8e5df56e7dc`](https://github.com/Rafaelvsmarques/restoreproof/commit/dca152d79a6278ee01d71cd9a608e8e5df56e7dc).
- Aplicação: Backup isolado, manifesto SHA-256, verificação e restauração sem sobrescrita.
- Cargos/áreas relacionados: Infraestrutura, continuidade e recuperação.
- Limitações: Sem manifesto assinado, snapshots ou preservação integral de metadados/ACL.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Grounded KB
- Commit inicial de implementação: [`6fcf60387b8fd4938e236b95dc0742dd8849844f`](https://github.com/Rafaelvsmarques/grounded-kb/commit/6fcf60387b8fd4938e236b95dc0742dd8849844f).
- Inicialização do repositório/README: [`e9abe975177a8460f82ac30d6029c2cbbedbc9d0`](https://github.com/Rafaelvsmarques/grounded-kb/commit/e9abe975177a8460f82ac30d6029c2cbbedbc9d0).
- Aplicação: BM25 vs TF-IDF esparso por cosseno, fontes, abstenção, benchmark sintético.
- Cargos/áreas relacionados: Busca, conhecimento e IA aplicada.
- Limitações: Sem LLM/embeddings neurais; 5/8 abstenções corretas em ambos.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Webhook Reliable
- Commit inicial de implementação: [`b3868ff04d96e442d4e609253bd6664cbb39bff3`](https://github.com/Rafaelvsmarques/webhook-reliable/commit/b3868ff04d96e442d4e609253bd6664cbb39bff3).
- Inicialização do repositório/README: [`c1998831276f9213cf9c4d09c15f243d128840a3`](https://github.com/Rafaelvsmarques/webhook-reliable/commit/c1998831276f9213cf9c4d09c15f243d128840a3).
- Aplicação: HMAC, idempotência, fila persistente, retry, dead-letter, dashboard e cliente.
- Cargos/áreas relacionados: Integrações, suporte e backend.
- Limitações: Processamento manual, simulação local e sem integração de produção.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### SOC Triage
- Commit inicial de implementação: [`9d9de851c886d05db75e926556dd9c18fdd689e3`](https://github.com/Rafaelvsmarques/soc-triage/commit/9d9de851c886d05db75e926556dd9c18fdd689e3).
- Inicialização do repositório/README: [`d7941b2c582900f0167fecf8e727c8717f65fb76`](https://github.com/Rafaelvsmarques/soc-triage/commit/d7941b2c582900f0167fecf8e727c8717f65fb76).
- Aplicação: Logs sintéticos, normalização, dedupe, regras de alertas e revisão humana.
- Cargos/áreas relacionados: SOC defensivo, segurança.
- Limitações: Regras heurísticas, falsos positivos; sem SIEM e autenticação produtiva.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Patch Priority
- Commit inicial de implementação: [`45600892f3256e3c822d05bcea06bb7298e6cd03`](https://github.com/Rafaelvsmarques/patch-priority/commit/45600892f3256e3c822d05bcea06bb7298e6cd03).
- Inicialização do repositório/README: [`d7734512b15696512d008e06ccea559baebb2b78`](https://github.com/Rafaelvsmarques/patch-priority/commit/d7734512b15696512d008e06ccea559baebb2b78).
- Aplicação: Inventário e advisories mock, matching de versões, classificação explicável e CSV/JSON.
- Cargos/áreas relacionados: Governança, segurança defensiva.
- Limitações: Não usa CVEs reais, feeds, CVSS/EPSS ou remediação automática.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Artifact Timeline
- Commit inicial de implementação: [`1d1b1d0f9cb1e782b88fa2d88091954991b83e14`](https://github.com/Rafaelvsmarques/artifact-timeline/commit/1d1b1d0f9cb1e782b88fa2d88091954991b83e14).
- Inicialização do repositório/README: [`e5d179dde8f4cd493c9f5f31c998f62c10d471f7`](https://github.com/Rafaelvsmarques/artifact-timeline/commit/e5d179dde8f4cd493c9f5f31c998f62c10d471f7).
- Aplicação: CSV e SQLite estático somente leitura, UTC, dedupe e proveniência.
- Cargos/áreas relacionados: Forense digital, dados.
- Limitações: Sem inferência DST, fonte independente ou validação jurídica.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Media Integrity
- Commit inicial de implementação: [`04d9225b23caca6f042f49f09e71127a61476e13`](https://github.com/Rafaelvsmarques/media-integrity/commit/04d9225b23caca6f042f49f09e71127a61476e13).
- Inicialização do repositório/README: [`2f647ce27cbed78f0c3a460ac38991b523c80302`](https://github.com/Rafaelvsmarques/media-integrity/commit/2f647ce27cbed78f0c3a460ac38991b523c80302).
- Aplicação: Hash incremental e ffprobe local opcional, WAV sintético, exportação JSON.
- Cargos/áreas relacionados: Forense de mídia, documentação.
- Limitações: Não comprova autenticidade/autoria; sem sandbox de parser.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Agent Guardrails
- Commit inicial de implementação: [`3e0c247cf7827f7fc6400a30463e103390482a15`](https://github.com/Rafaelvsmarques/agent-guardrails/commit/3e0c247cf7827f7fc6400a30463e103390482a15).
- Inicialização do repositório/README: [`90afa37bc6c6d710f5fc08ecca444f47530817d9`](https://github.com/Rafaelvsmarques/agent-guardrails/commit/90afa37bc6c6d710f5fc08ecca444f47530817d9).
- Aplicação: Allowlist tipada, aprovação individual por digest/expiração, logs, ferramentas mock.
- Cargos/áreas relacionados: Governança de IA e segurança.
- Limitações: Sem LLM, efeitos reais ou identidade autenticada; anti-replay em memória.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Service Analytics
- Commit inicial de implementação: [`23f6e246dae59ab05b4bdf85c4d1d65a8f64ba93`](https://github.com/Rafaelvsmarques/service-analytics/commit/23f6e246dae59ab05b4bdf85c4d1d65a8f64ba93).
- Inicialização do repositório/README: [`33008214be8d0025f500bc65bb0157ab12956cba`](https://github.com/Rafaelvsmarques/service-analytics/commit/33008214be8d0025f500bc65bb0157ab12956cba).
- Aplicação: ETL de tickets sintéticos, SLA, MTTR, backlog, tendências e exportação.
- Cargos/áreas relacionados: BI, suporte e operações.
- Limitações: Sem pausas, feriados, reabertura, horas úteis.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Requirements Trace
- Commit inicial de implementação: [`1475c40b2708c81cc4c81dc69223d438c8a24a74`](https://github.com/Rafaelvsmarques/requirements-trace/commit/1475c40b2708c81cc4c81dc69223d438c8a24a74).
- Inicialização do repositório/README: [`c7afde1bae42515df4db5d7ac141cd1f19a55a19`](https://github.com/Rafaelvsmarques/requirements-trace/commit/c7afde1bae42515df4db5d7ac141cd1f19a55a19).
- Aplicação: Requisitos versionados, critérios Given/When/Then, vínculos testes, histórico e matriz.
- Cargos/áreas relacionados: QA, análise de requisitos.
- Limitações: Resultados de aceite da demonstração são manuais fictícios; sem integração produtiva.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Reconcile Desk
- Commit inicial de implementação: [`bd9c76db7091c7fa3cb437956208eab470d666a5`](https://github.com/Rafaelvsmarques/reconcile-desk/commit/bd9c76db7091c7fa3cb437956208eab470d666a5).
- Inicialização do repositório/README: [`68267d66a5c386c88873b212707097fd36b2cf8c`](https://github.com/Rafaelvsmarques/reconcile-desk/commit/68267d66a5c386c88873b212707097fd36b2cf8c).
- Aplicação: CSV, Decimal, correspondência exata, divergências e revisão, CSV/JSON.
- Cargos/áreas relacionados: Dados, automação administrativa.
- Limitações: Sem integração bancária, conversão cambial ou aprovação de pagamentos.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### DataJud Insights
- Commit inicial de implementação: [`30961659248ef96cf8f1ce62af68bbfe2ed7f086`](https://github.com/Rafaelvsmarques/datajud-insights/commit/30961659248ef96cf8f1ce62af68bbfe2ed7f086).
- Inicialização do repositório/README: [`2c6bd6d13baa61eb401f88e765149ab2510fd98a`](https://github.com/Rafaelvsmarques/datajud-insights/commit/2c6bd6d13baa61eb401f88e765149ab2510fd98a).
- Aplicação: Fixture sintética em formato de resposta, qualidade de dados, dedupe e agregações, HTML/CSV/JSON.
- Cargos/áreas relacionados: Dados, pesquisa e TI aplicada ao Judiciário.
- Limitações: Sem consulta real, chave de API, inferência de prazos ou dados de partes.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Signature Inspector
- Commit inicial de implementação: [`68b795f273c71a7759ae52bc2e40ddcb4796e739`](https://github.com/Rafaelvsmarques/signature-inspector/commit/68b795f273c71a7759ae52bc2e40ddcb4796e739).
- Inicialização do repositório/README: [`029d64c4d7040bf90e2701f77fbd7afb2d79b945`](https://github.com/Rafaelvsmarques/signature-inspector/commit/029d64c4d7040bf90e2701f77fbd7afb2d79b945).
- Aplicação: Scanner estrutural de PDF fictício, ByteRange, hashes integrais e dos intervalos.
- Cargos/áreas relacionados: Forense, segurança documental.
- Limitações: Não valida CMS, certificado, confiança, autenticidade ou validade jurídica; pdfsig não executado.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### Helpdesk Academy
- Commit inicial de implementação: [`2984407405026a84c99fbf7dbd2104cbbf3326e7`](https://github.com/Rafaelvsmarques/helpdesk-academy/commit/2984407405026a84c99fbf7dbd2104cbbf3326e7).
- Inicialização do repositório/README: [`a3c2fcc17bf7e0d7157d3a3fb78c83273aca729f`](https://github.com/Rafaelvsmarques/helpdesk-academy/commit/a3c2fcc17bf7e0d7157d3a3fb78c83273aca729f).
- Aplicação: Cinco casos fictícios N1/N2, dicas, explicações e rubrica determinística.
- Cargos/áreas relacionados: Suporte remoto, ensino.
- Limitações: Rubrica não validada por instrutores nem prova de eficácia/competência profissional.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.

### CRM Signal
- Commit inicial de implementação: [`4fcc14aac3cfe4bb0098bcbdb156ce6cecbae8c2`](https://github.com/Rafaelvsmarques/crm-signal/commit/4fcc14aac3cfe4bb0098bcbdb156ce6cecbae8c2).
- Inicialização do repositório/README: [`277e869b5b855acc2e9aa843943802d2e260569d`](https://github.com/Rafaelvsmarques/crm-signal/commit/277e869b5b855acc2e9aa843943802d2e260569d).
- Aplicação: ETL de leads fictícios, dedupe, funil, coortes e exportação agregada.
- Cargos/áreas relacionados: BI, operações, automação comercial.
- Limitações: Sem scoring individual, previsões comerciais ou dados de clientes reais.
- Próxima ação: reproduzir a demonstração e revisar os riscos antes de ampliar o escopo.


## Acompanhamento e estudo pelo mantenedor

| Horizonte | Resultado esperado a verificar |
|---|---|
| 7 dias | Clonar e executar API Incident Lab e SupportOps AI; reproduzir testes, explicar REST, códigos HTTP, logs, SQLite e triagem. |
| 15 dias | Aprender Git branches e PRs de verdade; introduzir uma melhoria pequena e explicável, com novo teste e revisão. |
| 30 dias | Reproduzir os cinco MVPs principais, validar interfaces em navegador e Windows, aprender Docker sem expor serviços. |
| 60 dias | Aprofundar APIs, SQL, logs, troubleshooting, revisão de dependências e qualidade do portfólio; praticar entrevistas do INTERVIEW_GUIDE. |
| 90 dias | Evoluir SupportOps com modelo local opcional apenas após avaliação e controle humano; avaliar segurança e integração. |
| 180 dias | Aprofundar Evidence Ledger (âncoras, ameaça, integridade), DocFlow (parser seguro/revisão) e InfraWatch (integração local), documentar resultados reais. |
| 365 dias | Manter os melhores projetos, produzir contribuições upstream reais, validar demanda comercial com entrevistas/pilotos autorizados; lançar versões só após revisão humana. |

Carga sugerida: 5 h/semana = foco nos projetos 01 e 02; 10 h/semana = acrescentar 03 e revisão dos demais; 20 h/semana = aprofundar os cinco prioritários, testes e contribuição open source. Cronograma orientativo, não promessa de contratação, domínio técnico ou faturamento.

## Hipóteses comerciais — não validadas

- Pequenas empresas e equipes de TI: diagnóstico, triagem de chamados, backup e observabilidade.
- Profissionais de documentação e forense: integridade, organização, rastreabilidade e fluxos de revisão (sem tratamento de casos reais nestes MVPs).
- Equipes de operações e QA: rastreabilidade de requisitos, conciliação, indicadores e governança de integrações.
- Validar as hipóteses com entrevistas, estudos de concorrência e pilotos fictícios/autorizados. Custos de infraestrutura incremental local visados: R$ 0 usando equipamento existente; sem estimativas de receita comprovada.

## Referências de alinhamento

- [OWASP API Security Developer Guide](https://devguide.owasp.org/en/07-training-education/07-api-top-ten/)
- [NIST IR 8387: Digital Evidence Preservation](https://nvlpubs.nist.gov/nistpubs/ir/2022/NIST.IR.8387.pdf)
- [OpenTelemetry: Signals](https://opentelemetry.io/docs/concepts/signals/)
- [DataJud API pública — CNJ](https://datajud-wiki.cnj.jus.br/api-publica/)
- [GitHub Actions: Billing and usage](https://docs.github.com/en/actions/concepts/billing-and-usage)
- [Infor — Development Support Engineer](https://careers.infor.com/en/postings/d080f4ee-68b9-4f1a-a1dc-93bc04d7ca62) (exemplo de requisitos de mercado: REST, logs, troubleshooting, comunicação).
- [DocuSign — Technical Support Engineer](https://careers.docusign.com/careers-home/jobs/30048) (exemplo de requisitos: APIs, webhooks, OAuth e análise de sistemas distribuídos).

## English note
All projects are AI-assisted educational MVPs with synthetic examples and reproduction instructions. Automated tests and CI are verified; neither professional proficiency nor production readiness is inferred. See each project's AI_USAGE, SECURITY and INTERVIEW_GUIDE before using or presenting its implementation.
