<!-- README.md | Vitalia Kit v0.0.1 | 05-12-2026 13:04(GMT-04:00) -->
**README.md | Vitalia Kit v0.0.1 | 05-12-2026 13:04(GMT-04:00)**

# 🧠 Painel de Contexto — vitalia-docs

![Status](https://img.shields.io/badge/Status-Ativo-green?style=flat-square)
![Semáforo](https://img.shields.io/badge/Sem%C3%A1foro-Sincronizado-green?style=flat-square)
![Modo](https://img.shields.io/badge/Modo-dual--repo-blue?style=flat-square)
![Sync](https://img.shields.io/badge/Sync-05--12--2026%2013%3A04%3A43%28GMT--04%3A00%29-informational?style=flat-square)
![Grounding](https://img.shields.io/badge/Grounding-OK-green?style=flat-square)

> **Vitalia Kit v0.0.1 — Ledger de Memória Persistente e Orquestração Multi-Máquina.**  
> Este repositório armazena o histórico distribuído, decisões arquiteturais, aprendizados consolidados e projeções de grounding das sessões de trabalho do Vitalia Kit.

---

## 📡 Topologia de Shards & Sincronização

<div align="center">

```mermaid
flowchart TD
    HUB["vitalia-docs (Session Ledger)"]
    SHARD_1["servido — Auditoria integral da Spec 011 em vitalia-kit, hot"]
    HUB --> SHARD_1
    SHARD_2["servido — Auditoria pós-SDD Spec 010 no vitalia-kit, correçã"]
    HUB --> SHARD_2
    SHARD_3["('servido', '72a556ad') — Auditoria Pré-Bootstrap pós-Spec 009 do vitalia-ki"]
    HUB --> SHARD_3
    SHARD_4["('servido', '72a556ad') — Alinhamento plano_execucao_hotfix_spec008_spec009."]
    HUB --> SHARD_4
    SHARD_5["('servido', '72a556ad') — Criação dos 10 novos schemas (#25-#34), pacotes de"]
    HUB --> SHARD_5
    SHARD_6["servido — Auditoria integral do kit ativo (34 workflows, 24 "]
    HUB --> SHARD_6
    SHARD_7["('servido', '72a556ad') — Validação Rodada 3 (Spec 007 / 48c9eac), teste 2x "]
    HUB --> SHARD_7
    SHARD_8["72a556ad — Rodada 2 de testes do Vitalia Kit v0.0.1, análise "]
    HUB --> SHARD_8
    SHARD_9["72a556ad — Auditoria de prontidão Turno 1 do Vitalia Kit v0.0"]
    HUB --> SHARD_9
```

</div>

---

## 🖥️ Máquinas e Status Atual

<table>
  <thead>
    <tr>
      <th align="left">Máquina / ID</th>
      <th align="left">Tarefa Atual</th>
      <th align="center">Ambiente</th>
      <th align="center">Status</th>
      <th align="left">Último Sync</th>
      <th align="left">Próximo Passo (P0)</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><code>servido</code> (72a556ad)</td><td>Auditoria integral da Spec 011 em vitalia-kit, hotfix de handoff reverso nos prompts e encadeamento da Fase 4 (Spec 012) em PLANO_ANCORA_CORRECOES_VITALIA_KIT.md</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>05-12-2026 13:04:43(GMT-04:00)</td><td>Executar bash kit-bootstrap.sh -y (T012) e commit da Spec 011 no repositório vitalia-kit para atualizar ~/.vitalia-kit/, instalar no novo projeto de teste via vitalia-install-project para validação em uso real e, após o teste, retomar a Fase 4 (Spec 012) em PLANO_ANCORA_CORRECOES_VITALIA_KIT.md.</td></tr>
    <tr><td><code>servido</code> (72a556ad)</td><td>Auditoria pós-SDD Spec 010 no vitalia-kit, correção de {{args}}/P12 e sensor_path_hygiene (.md), e consolidação completa da Fase 3 (Spec 011) no Plano Âncora</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>05-12-2026 10:06:34(GMT-04:00)</td><td>Concluir a revisão/convergência, commit e bash kit-bootstrap.sh da Spec 011 (specs/011-fechamento-determinismo-zero-legado) no repositório vitalia-kit (working tree sobre 957c163) e sincronizar projetos clientes via vitalia-install-project.</td></tr>
    <tr><td><code>('servido', '72a556ad')</code> (72a556ad)</td><td>Auditoria Pré-Bootstrap pós-Spec 009 do vitalia-kit (HEAD 74307e0), análise de fluxos críticos e reorganização canônica de vitalia-docs/docs/</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>30-11-2026 15:16:01(GMT-04:00)</td><td>No próximo turno no repositório vitalia-kit, executar a Fase 1 de vitalia-docs/docs/PLANO_ANCORA_CORRECOES_VITALIA_KIT.md (corrigir GuardianContextV2._load_session_context(), cmd_consolidate, sensor_path_hygiene.py com .md e ajustes de CLI/placeholders) e em seguida conduzir a Fase 2 (Spec 010 + bash kit-bootstrap.sh) para atualizar ~/.vitalia-kit/.</td></tr>
    <tr><td><code>('servido', '72a556ad')</code> (72a556ad)</td><td>Alinhamento plano_execucao_hotfix_spec008_spec009.md com Specs 009/010, criação dos schemas #35-#36 (100% cobertura) e atualização de CONTRATOS_WORKFLOWS_SDD.md e mapa-testes-vitalia-kit.md</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>27-11-2026 10:42:05(GMT-04:00)</td><td>Executar a Spec 009 no repositório vitalia-kit (HEAD 8ca2398) usando docs/schemas/ (#25-#36), docs/CONTRATOS_WORKFLOWS_SDD.md e docs/handoff-spec-009-determinismo-schemas-camada3-v0.0.1.md, seguida da Spec 010.</td></tr>
    <tr><td><code>('servido', '72a556ad')</code> (72a556ad)</td><td>Criação dos 10 novos schemas (#25-#34), pacotes de handoff Specs 009/010, atualização integral de CONTRATOS_WORKFLOWS_SDD.md (34 TOMLs, 25 GPs, 34 schemas) e limpeza da Camada 3</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>27-11-2026 06:07:40(GMT-04:00)</td><td>Levar docs/schemas/, docs/CONTRATOS_WORKFLOWS_SDD.md, docs/handoff-spec-009-determinismo-schemas-camada3-v0.0.1.md e docs/handoff-spec-010-contratos-toml-catalogos-v0.0.1.md para o repositório vitalia-kit e executar a Spec 009 seguida da Spec 010.</td></tr>
    <tr><td><code>servido</code> (72a556ad)</td><td>Auditoria integral do kit ativo (34 workflows, 24 schemas, código Python/Bash) pós-Specs 007/008 e brainstorming de escopo das Specs 009/010</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>26-11-2026 17:01:05(GMT-04:00)</td><td>Escrever os 9 schemas faltantes (ambiguity_findings, end_payload, grounding_decisions_payload, architect_mode_diagnostics, architect_modes, ambiguity_taxonomy_catalog, data_storage_index_entry, session_ledger, project_config) mais design_tokens opcional, e o pacote de handoff da Spec 009 (código Python determinístico) e Spec 010 (contratos .toml/catálogos), em vitalia-docs/docs/, seguindo docs/brainstorming-auditoria-kit-ativo-spec-009-010-v0.0.1.md.</td></tr>
    <tr><td><code>('servido', '72a556ad')</code> (72a556ad)</td><td>Validação Rodada 3 (Spec 007 / 48c9eac), teste 2x install-project append, sincronização documental em vitalia-docs e pacote de handoff Rodada 4 (Spec 008)</td><td align="center"><code>session-end</code></td><td align="center">completed</td><td>25-11-2026 20:00:43(GMT-04:00)</td><td>Executar a Spec 008 no repositório vitalia-kit usando docs/handoff-rodada-4-portao-p03-v0.0.1.md e docs/templates/grounding_audit_template.md (corrigir research.toml, unificar contrato de evidências P03 e aplicar Opção A nos 6 pontos).</td></tr>
    <tr><td><code>—</code> (72a556ad)</td><td>Rodada 2 de testes do Vitalia Kit v0.0.1, análise de GuardianContextV2/data_storage_io/pipeline.json e pacote de handoff para Rodada 3</td><td align="center"><code>dual-repo</code></td><td align="center">completed</td><td>24-11-2026 20:36(GMT-04:00)</td><td>Levar o pacote da Rodada 3 (handoff-rodada-3-vitalia-kit-v0.0.1.md, guias de correção do Memorando/Contratos, dashboard_template_referencia.md e mapa-testes-vitalia-kit.md) para a máquina do vitalia-kit, aplicar correções em source/ e validar T1-T7.</td></tr>
    <tr><td><code>—</code> (72a556ad)</td><td>Auditoria de prontidão Turno 1 do Vitalia Kit v0.0.1 e consolidação documental em vitalia-docs</td><td align="center"><code>dual-repo</code></td><td align="center">completed</td><td>24-11-2026 10:22(GMT-04:00)</td><td>Retestar a nova versão corrigida do Vitalia Kit v0.0.1 (Turno 2) validando os itens do handoff e, após estabilização do código, reconciliar docs/CONTRATOS_WORKFLOWS_SDD.md.</td></tr>
  </tbody>
</table>

---

## 🎯 Sessão Ativa em Destaque

- **Máquina:** `servido` (`72a556ad`)
- **Shard ID:** `72a556ad_05122026130443_db08ae`
- **Tarefa:** Auditoria integral da Spec 011 em vitalia-kit, hotfix de handoff reverso nos prompts e encadeamento da Fase 4 (Spec 012) em PLANO_ANCORA_CORRECOES_VITALIA_KIT.md
- **Status:** `completed` | **Último Sync:** `05-12-2026 13:04:43(GMT-04:00)`
- **Próximo Passo (P0):** Executar bash kit-bootstrap.sh -y (T012) e commit da Spec 011 no repositório vitalia-kit para atualizar ~/.vitalia-kit/, instalar no novo projeto de teste via vitalia-install-project para validação em uso real e, após o teste, retomar a Fase 4 (Spec 012) em PLANO_ANCORA_CORRECOES_VITALIA_KIT.md.

---

## 📚 Histórico, Decisões, Aprendizados & Guard Rails

<details>
<summary><strong>🔍 Clique para expandir o Histórico Completo de Sessões</strong></summary>

<br/>

- **`05-12-2026 13:04:43(GMT-04:00)`** — `servido` (`72a556ad_05122026130443_db08ae`): Auditoria integral da Spec 011 em vitalia-kit, hotfix de handoff reverso nos prompts e encadeamento da Fase 4 (Spec 012) em PLANO_ANCORA_CORRECOES_VITALIA_KIT.md *(Próximo: Executar bash kit-bootstrap.sh -y (T012) e commit da Spec 011 no repositório vitalia-kit para atualizar ~/.vitalia-kit/, instalar no novo projeto de teste via vitalia-install-project para validação em uso real e, após o teste, retomar a Fase 4 (Spec 012) em PLANO_ANCORA_CORRECOES_VITALIA_KIT.md.)*
- **`05-12-2026 10:06:34(GMT-04:00)`** — `servido` (`72a556ad_05122026100634_0b554e`): Auditoria pós-SDD Spec 010 no vitalia-kit, correção de {{args}}/P12 e sensor_path_hygiene (.md), e consolidação completa da Fase 3 (Spec 011) no Plano Âncora *(Próximo: Concluir a revisão/convergência, commit e bash kit-bootstrap.sh da Spec 011 (specs/011-fechamento-determinismo-zero-legado) no repositório vitalia-kit (working tree sobre 957c163) e sincronizar projetos clientes via vitalia-install-project.)*
- **`30-11-2026 15:16:01(GMT-04:00)`** — `('servido', '72a556ad')` (`72a556ad_30112026151601_42efd8`): Auditoria Pré-Bootstrap pós-Spec 009 do vitalia-kit (HEAD 74307e0), análise de fluxos críticos e reorganização canônica de vitalia-docs/docs/ *(Próximo: No próximo turno no repositório vitalia-kit, executar a Fase 1 de vitalia-docs/docs/PLANO_ANCORA_CORRECOES_VITALIA_KIT.md (corrigir GuardianContextV2._load_session_context(), cmd_consolidate, sensor_path_hygiene.py com .md e ajustes de CLI/placeholders) e em seguida conduzir a Fase 2 (Spec 010 + bash kit-bootstrap.sh) para atualizar ~/.vitalia-kit/.)*
- **`27-11-2026 10:42:05(GMT-04:00)`** — `('servido', '72a556ad')` (`72a556ad_27112026104205_d2e0a1`): Alinhamento plano_execucao_hotfix_spec008_spec009.md com Specs 009/010, criação dos schemas #35-#36 (100% cobertura) e atualização de CONTRATOS_WORKFLOWS_SDD.md e mapa-testes-vitalia-kit.md *(Próximo: Executar a Spec 009 no repositório vitalia-kit (HEAD 8ca2398) usando docs/schemas/ (#25-#36), docs/CONTRATOS_WORKFLOWS_SDD.md e docs/handoff-spec-009-determinismo-schemas-camada3-v0.0.1.md, seguida da Spec 010.)*
- **`27-11-2026 06:07:40(GMT-04:00)`** — `('servido', '72a556ad')` (`72a556ad_27112026060740_790e99`): Criação dos 10 novos schemas (#25-#34), pacotes de handoff Specs 009/010, atualização integral de CONTRATOS_WORKFLOWS_SDD.md (34 TOMLs, 25 GPs, 34 schemas) e limpeza da Camada 3 *(Próximo: Levar docs/schemas/, docs/CONTRATOS_WORKFLOWS_SDD.md, docs/handoff-spec-009-determinismo-schemas-camada3-v0.0.1.md e docs/handoff-spec-010-contratos-toml-catalogos-v0.0.1.md para o repositório vitalia-kit e executar a Spec 009 seguida da Spec 010.)*
- **`26-11-2026 17:01:05(GMT-04:00)`** — `servido` (`72a556ad_26112026170105_4f20e5`): Auditoria integral do kit ativo (34 workflows, 24 schemas, código Python/Bash) pós-Specs 007/008 e brainstorming de escopo das Specs 009/010 *(Próximo: Escrever os 9 schemas faltantes (ambiguity_findings, end_payload, grounding_decisions_payload, architect_mode_diagnostics, architect_modes, ambiguity_taxonomy_catalog, data_storage_index_entry, session_ledger, project_config) mais design_tokens opcional, e o pacote de handoff da Spec 009 (código Python determinístico) e Spec 010 (contratos .toml/catálogos), em vitalia-docs/docs/, seguindo docs/brainstorming-auditoria-kit-ativo-spec-009-010-v0.0.1.md.)*
- **`25-11-2026 20:00:43(GMT-04:00)`** — `('servido', '72a556ad')` (`72a556ad_25112026200043_68afb5`): Validação Rodada 3 (Spec 007 / 48c9eac), teste 2x install-project append, sincronização documental em vitalia-docs e pacote de handoff Rodada 4 (Spec 008) *(Próximo: Executar a Spec 008 no repositório vitalia-kit usando docs/handoff-rodada-4-portao-p03-v0.0.1.md e docs/templates/grounding_audit_template.md (corrigir research.toml, unificar contrato de evidências P03 e aplicar Opção A nos 6 pontos).)*
- **`24-11-2026 20:36(GMT-04:00)`** — `—` (`72a556ad_20261124_2036`): Rodada 2 de testes do Vitalia Kit v0.0.1, análise de GuardianContextV2/data_storage_io/pipeline.json e pacote de handoff para Rodada 3 *(Próximo: Levar o pacote da Rodada 3 (handoff-rodada-3-vitalia-kit-v0.0.1.md, guias de correção do Memorando/Contratos, dashboard_template_referencia.md e mapa-testes-vitalia-kit.md) para a máquina do vitalia-kit, aplicar correções em source/ e validar T1-T7.)*
- **`24-11-2026 10:22(GMT-04:00)`** — `—` (`72a556ad_20261124_1022`): Auditoria de prontidão Turno 1 do Vitalia Kit v0.0.1 e consolidação documental em vitalia-docs *(Próximo: Retestar a nova versão corrigida do Vitalia Kit v0.0.1 (Turno 2) validando os itens do handoff e, após estabilização do código, reconciliar docs/CONTRATOS_WORKFLOWS_SDD.md.)*
</details>

<details>
<summary><strong>⚖️ Clique para expandir as Decisões Arquiteturais Consolidadas</strong></summary>

<br/>

| Máquina (ID) | Decisão Arquitetural | Impacto / Racional |
| :--- | :--- | :--- |
| `72a556ad` | Formalizar ADR-0014 em MEMORANDO DE ARQUITETURA.md e congelar CONTRATOS_WORKFLOWS_SDD.md até a validação do Turno 2 sobre a versão corrigida do Vitalia Kit. | Evitar retrabalho em manual de ~4.000 linhas enquanto a spec de correções estabiliza código, prompts e flags CLI. |
| `72a556ad` | Descontinuar .vitalia/pipeline.json e .vitalia/pipe.json em definitivo; o transporte de estado em filesystem opera via data_storage/context/, data_storage/handoffs/ e payloads transitórios em .vitalia/. | Nenhum script Python em src/ consome pipe.json ou pipeline.json; o controle de estado entre etapas já foi resolvido pelos envelopes de contexto e handoffs. |
| `72a556ad` | Erradicar .vitalia/session/data (zero tolerância), unificar renderização de dashboards em componente único orientado a templates (foco Rodada 3 no session_repo/README.md) e restringir GuardianContextV2 ao resgate direto de phase_guardrails e phase_profiles. | Evitar inchaço de escopo na Rodada 3, garantindo primeiro o painel rico de sessão e a restauração estrutural de GuardianContextV2, deixando expansão de phase_profiles para spec futura. |
| `72a556ad` | Adotar Opção A em todos os 6 pontos de alinhamento com RASCUNHO_PORTAO_GROUNDING_P03.md mais correção obrigatória dos Achados Extras A (research.toml) e B (contrato de evidências P03), consolidando o pacote da Rodada 4 (Spec 008) em vitalia-docs antes de alterar source/. | Preservar P01 (SDD Pipeline Inviolability) e entregar um pacote completo e visualmente refinado (grounding_audit_template.md + handoff-rodada-4-portao-p03-v0.0.1.md) para a Spec 008 no repositório vitalia-kit. |
| `72a556ad` | Dividir a evolução em Spec 009 (schemas novos, sdd_ambiguity_scorer.py determinístico com --resolve, vitalia_handoff.py por flags CLI, fechamento do fluxo 1A P03 N2/N3/N4/N5, indexação e limpeza da Camada 3) e Spec 010 (restauração declarativa dos 34 .toml, guardian.schemas, checklist Ponto 1 e fontes 6b/6c). | Separar engenharia Python testável de curadoria declarativa de prompts evita specs inchadas e entrega funções determinísticas antes dos contratos que as invocam. |
| `72a556ad` | O LLM deve manipular arquivos sempre ancorado em schemas: injetar guardian.schemas no envelope §11, preferir flags CLI determinísticas a edição manual de JSON e criar os schemas faltantes em OpenAPI 3.0.3 limpo. | Reduz arbitrariedade do LLM, concentra cálculo e validação em Python fail-closed e mantém o LLM apenas no julgamento semântico. |
| `72a556ad` | Superar D-20261124-01 e consolidar CONTRATOS_WORKFLOWS_SDD.md como Oráculo Normativo de Estado-Alvo Pós-Specs 007–010 (34 TOMLs, 25 GPs, 34 schemas OpenAPI 3.0.3 integrais), vinculando-o aos handoffs das Specs 009 e 010. | Permite que as próximas specs usem o manual atualizado como âncora básica de critérios de sucesso (SC-xxx) e paridade automatizada. |
| `72a556ad` | Adotar Opção 1: incorporar zero retrocompatibilidade em GroundingDomainUpdater (N2), filtro $schema em latest_handoff() (N4) e Guardrails G3/G4 na Spec 009, mantendo Ponto 1, Ponto 6b/6c (overlays reais) e higiene README/RASCUNHO na Spec 010. | Preserva a fronteira pura entre engenharia Python/Schemas (Spec 009) e contratos declarativos/docs (Spec 010) sem retrabalho. |
| `72a556ad` | Remover blocos JSON e descrições internas de código dos prompts .toml, instruindo o uso de guardian_json.schemas[...] e preservando o conteúdo técnico em docs/insumos-documentacao-scripts-prompts.md. | Mantém prompts enxutos e desacoplados da implementação interna dos scripts enquanto preserva insumo para a documentação oficial. |
| `72a556ad` | Estacionar a manutenção de sdd_ambiguity_scorer.py e grounding_domain_updater.py para após a Spec 010, priorizando antes as correções P0 (GuardianContextV2, cmd_consolidate), sensor_path_hygiene (.md) e o alinhamento dos 34 TOMLs / 25 GPs. | Permite estabilizar o kit global ~/.vitalia-kit/ primeiro com a Spec 010 antes de refatorar os módulos de scoring e curadoria HITL. |
| `72a556ad` | Adotar regra explícita de alinhamento arquivo vs. schema: campos legados/redundantes são removidos de ambos; campos funcionais usados no pipeline atual (ex.: hitl_on_use) são adicionados ao schema. | Elimina retrocompatibilidade desnecessária e mantém os contratos OpenAPI 3.0.3 fiéis ao pipeline ativo. |
| `72a556ad` | Limpar vitalia-docs/docs/ mantendo 7 documentos canônicos (4 preservados + HISTORICO_EVOLUCAO_SPECS_E_DEFEITOS.md, CONTRATOS_ESTADO_ATUAL_KIT.md e PLANO_ANCORA_CORRECOES_VITALIA_KIT.md). | Centraliza o histórico cronológico, o estado atual e o plano-âncora para o próximo turno no vitalia-kit. |
| `72a556ad` | Erradicar {{args}} dos 5 TOMLs (architect, clarify, session-start, session-end, session-consolidate) e de CONTRATOS_WORKFLOWS_SDD.md, mantendo quarentena P12 estrita em vitalia_hook_runner.py via guardian_json.session_context.user_input. | Mantém conformidade com OWASP LLM01 (P12) e elimina falhas fail-closed por placeholder literal não resolvido. |
| `72a556ad` | Unificar os módulos estacionados (3.1/3.2) às 6 lacunas levantadas na auditoria integral dentro da Fase 3 (itens 3.1 a 3.7, Spec 011) de PLANO_ANCORA_CORRECOES_VITALIA_KIT.md. | Assegura fechamento integral de determinismo, schemas, VRSS, P06 e zero legado em um único plano-âncora rastreável. |
| `72a556ad` | Corrigir antes do bootstrap T012 exclusivamente as chamadas quebradas vitalia_handoff.py create --direction reverse em architect.toml, gp_research.yaml e CONTRATOS_WORKFLOWS_SDD.md, mantendo os demais achados para a Spec 012. | Evita falha imediata ao acionar sub-agentes com handoff reverso durante o teste real de uso do kit sem reabrir o escopo congelado da Spec 011. |
| `72a556ad` | Encadear a Fase 4 (Spec 012) em vitalia-docs/docs/PLANO_ANCORA_CORRECOES_VITALIA_KIT.md mantendo-a estacionada até a conclusão de T012 e do teste prático em um novo projeto. | Preserva o encadeamento cronológico e permite incorporar feedbacks reais do projeto de teste antes de especificar a Spec 012. |
</details>

<details>
<summary><strong>💡 Clique para expandir os Aprendizados Consolidados</strong></summary>

<br/>

| Máquina (ID) | Categoria | Aprendizado | Racional |
| :--- | :---: | :--- | :--- |
| `72a556ad` | `KIT` | A auditoria comparativa com kit_src, vitalia-kit/source e execução real em sandbox isolado revelou discrepâncias de caminhos (Camada 3), validadores ausentes em constitution.yaml e divergência entre CONTRATOS_WORKFLOWS_SDD.md e os TOMLs/GPs compilados. | Testes executados diretamente no runtime isolado e com repositórios GitHub reais expõem falhas de integração (ex.: históricos Git divergentes e imports sem sys.path) invisíveis em testes unitários mockados. |
| `72a556ad` | `KIT` | Alterações em source/layers/ (gp_*.yaml, constitution/base.yaml, extensions/*.toml) são a única fonte de verdade compilada por vitalia_layer_compiler.py; editar profiles/ ou extensions/ compilados gera deriva, e achatar chaves (phase/role/guardrails sem phase_guardrails) silencia GuardianContextV2 com {}. | Auditoria direta em git@github.com:andreticba/vitalia-kit.git e execução real do hook brainstorming.toml mostraram phase_guardrails: {} e phase_profiles: {} vazios no envelope. |
| `72a556ad` | `KIT` | A inspeção direta do código-fonte revelou defeitos invisíveis via --help: research.toml com prompt de Revisor Científico (recursão infinita) e incompatibilidade de nomes de campos entre evidence_record.schema.json, vitalia_grounding_validator.py --mode evidence e grounding_audit_renderer.py. | Validar contratos reais lendo o código e schemas em conjunto evita falsos positivos de prontidão quando testes unitários mockam campos divergentes. |
| `72a556ad` | `KIT` | 33 de 34 workflows não referenciam schemas e GuardianContextV2 não injeta schemas JSON no envelope §11; 14 workflows estão reduzidos a stubs de 8 linhas e 13 têm reads/writes vazios. | Auditoria automatizada sobre extensions/*.toml compilados confrontada com CONTRATOS_WORKFLOWS_SDD.md mostrou que a compressão de prompts perdeu protocolos, comandos CLI e contratos de arquivos. |
| `72a556ad` | `KIT` | sdd_ambiguity_scorer.py usa json.loads em arquivos YAML, lê chaves inexistentes (weights/severity_multipliers) e vitalia_handoff.py create não aceita as flags usadas nos contratos; defeitos invisíveis a testes que usam fixtures próprias. | Leitura do código confrontada com os contratos dos workflows e com os schemas reais revelou divergências que os testes unitários mockados não detectam. |
| `72a556ad` | `KIT` | index.jsonl só é alimentado por vitalia_hook_runner (context/); scan_environment varre o disco enquanto vitalia_tmp_cleanup depende do índice, deixando arquivos órfãos sem limpeza. | Comprovado em vitalia-docs: 15 .json físicos em context/ contra 12 entradas no index.jsonl. |
| `72a556ad` | `PROJETO` | Specs grandes degradam a qualidade; dividir em Spec 009 (código Python determinístico e schemas) e Spec 010 (contratos declarativos .toml/catálogos) preserva a maturidade do MVP. | Orientação explícita do usuário após a degradação observada nos turnos anteriores por excesso de escopo. |
| `72a556ad` | `KIT` | O manual CONTRATOS_WORKFLOWS_SDD.md anterior possuía blocos .toml não parseáveis por tomllib, escala divergente em ambiguity_scoring (75.0 vs 30.0 real) e omissão de gp_converge.yaml; validar o documento programaticamente contra tomllib, jsonschema e Guardrail G1 elimina deriva normativa. | Garante que o manual sirva de oráculo direto para testes automatizados de paridade nas Specs 009 e 010. |
| `72a556ad` | `KIT` | A inspeção direta de vitalia-kit/source/layers/grounding/overlays/ revelou apenas clinical_health.yaml e stack_fullstack.yaml (não health.yaml/web.yaml/etc.), e a varredura de .vitalia/ identificou .vitalia/agent_preserver.manifest.json (#35) e .vitalia/extensions.yml (#36) descobertos por schemas. | Garante 100% de cobertura OpenAPI 3.0.3 (36 schemas) sobre todo JSON/JSONL/YAML e evita erro de caminho na Spec 010. |
| `72a556ad` | `KIT` | Prompts .toml não devem conter blocos JSON hardcoded nem descrições internas da implementação dos scripts; devem apenas instruir o comando CLI exato e referenciar guardian_json.schemas[...]. | Evita dessincronização entre texto de prompt e código Python em evolução, reduzindo risco de alucinação pelo LLM. |
| `72a556ad` | `KIT` | ldata['shards'][0] em session_ledger.json não garante proveniência da máquina atual; leitores de P0 precisam ordenar por last_sync e verificar machine_id. | Em fluxos multi-máquina, o shard mais recente globalmente pode pertencer a outra estação sincronizada. |
| `72a556ad` | `PROJETO` | Manter explicitamente em vitalia-docs/docs/ o Oráculo Estado-Alvo (CONTRATOS_WORKFLOWS_SDD.md) separado do Espelho Estado Atual (CONTRATOS_ESTADO_ATUAL_KIT.md) elimina ambiguidade entre o código vigente e o alvo da próxima spec. | Permite planejar correções e a Spec 010 com rastreabilidade direta sem poluir docs/ com dezenas de handoffs antigos. |
| `72a556ad` | `KIT` | A quarentena P12 (OWASP LLM01) impede interpolar user_args em guardian.prompt; prompts .toml devem referenciar guardian_json.session_context.user_input em vez de {{args}} literal para não acionar bloqueios fail-closed em CLIs como sdd_architect_mode_classifier.py. | Garante segurança contra prompt injection sem quebrar comandos CLI instruídos nos prompts. |
| `72a556ad` | `KIT` | Filtros de comentários de código (#, *) não devem ser aplicados a arquivos .md em sensor_path_hygiene.py, pois silenciam vazamentos de caminhos em títulos Markdown e itens de lista com asterisco. | Evita falsos negativos na auditoria de segurança/higiene em documentação e specs. |
| `72a556ad` | `KIT` | A leitura integral dos 42 módulos de src/ e bin/ revelou 6 lacunas não cobertas por testes unitários mockados: vazamento cross-project em scope local sem project, assinaturas P06 antigas em sensor_tokens_leak.py, get_machine_id() sem .lower() em vrss_exec.py e ausência de re-renderização de README.md no vitalia_tmp_cleanup.py. | Fundamentou a expansão completa da Fase 3 (Spec 011) no PLANO_ANCORA_CORRECOES_VITALIA_KIT.md. |
| `72a556ad` | `KIT` | A inspeção entre módulos após a Spec 011 revelou vazamento de scope='local' no envelope §11 em GuardianContextV2.build_context(), colisão por id e herança de prev['project'] em _promote_to_catalog(), sobrescrita de múltiplas rejected_url por domain em cmd_record_grounding_decision(), e chamadas quebradas vitalia_handoff.py create --direction reverse sem --source/--target em architect.toml e gp_research.yaml. | Testes unitários isolados em grounding_renderer.py não cobriam a injeção bruta de grounding_domains em GuardianContextV2 nem chamadas textuais em prompts/perfis sem --source/--target. |
| `72a556ad` | `KIT` | Permanece resíduo adicional fora do backlog original da Spec 011: model_profile em 12 TOMLs e Schema #01, .vitalia/end_payload.json não removido em cmd_end(), linha === COMMAND === sem redação em vrss_exec.py, campo consumed_at não declarado no Schema #04 e risco de TypeError (naive vs tz-aware) em sensor_memory_ledger.parse_vitalia_timestamp(). | Centralizar essas descobertas na Fase 4 de PLANO_ANCORA_CORRECOES_VITALIA_KIT.md evita perda de rastreabilidade enquanto o foco imediato segue para o teste de uso real do kit. |
</details>

<details>
<summary><strong>🛡️ Clique para expandir os Guard Rails de Grounding e Domínios</strong></summary>

<br/>

| Projeção | Status | Domínios Projetados | Pendentes de Curadoria HITL |
| :--- | :---: | :--- | :---: |
| [GROUNDING_DOMAINS.md](./GROUNDING_DOMAINS.md) | Ativo | `security_practices`, `software_architecture`, `design_patterns`, `general_web`, `clinical_safety`, `regulations_compliance`, `python_packages`, `provedores_de_ia`, `web_frameworks`, `javascript_ecosystem`, `devops_ci`, `cloud_services` | `0` pendentes |

</details>

<details>
<summary><strong>🗄️ Clique para expandir o Resumo Numérico da Camada 3 (`data_storage`)</strong></summary>

<br/>

| Categoria | Itens Registrados |
| :--- | :---: |
| `context` | 24 |
| `handoffs` | 0 |
| `diagnostics` | 0 |
| `research` | 0 |
| `backups` | 0 |
| `telemetry` | 0 |
| `grounding_decisions` | 0 |
</details>

---

<sub>Painel gerado automaticamente pelo motor de contexto do Vitalia Kit (<code>vitalia_context_engine.py --action consolidate</code>).</sub>

