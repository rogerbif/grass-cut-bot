# Melhoria 253: Arquitetura Progressive Disclosure em 3 Camadas (`AGENTS.md` → `SKILL.md` → `references/`) (`v0.12.224-alpha`) 🧠⚡

## Resumo Executivo
Refatoração completa do sistema de diretrizes e skills do **Grass Cut Bot** para o padrão **Progressive Disclosure em 3 camadas**, reduzindo o custo fixo de contexto carregado automaticamente em todos os turnos de **9.660 bytes** (`GEMINI.md`) para **1.725 bytes** (`AGENTS.md`, economia de **82,1%**), preservando integralmente todos os 18 Mandamentos Invariantes sob demanda.

---

## Alterações Implementadas

### 1. Camada 1 — `AGENTS.md` (Sempre Carregado)
- Criado [`AGENTS.md`](../../AGENTS.md) com **1.725 bytes** contendo apenas regras universais: alvo Godot 4.7 (`GL Compatibility`, `720x1280`), Zero Warnings/tipagem estrita/Autoloads defensivos, PowerShell/UTF-8/Git no OneDrive, confirmação prévia em geradores de fases, economia de contexto (`tools/build_gd_graph.py` + subagente `research`) e ponteiro único para [`docs/PROJETO_GRASS_CUT_BOT.md`](../PROJETO_GRASS_CUT_BOT.md).
- Removido o legado `GEMINI.md` para evitar injeção duplicada de regras.

### 2. Camadas 2 e 3 — `.agents/skills/*/SKILL.md` e `references/`
- **`gameplay-e-arquitetura`:** criada skill para física 3D (Layers 1–4), corte radial, controles one-thumb, estilo Low Poly fosco, haptics/knockback, `PROCESS_MODE_ALWAYS`, botânica 100% individual e imutabilidade de metas concluídas no Top HUD, com detalhamento em `references/guardrails-gameplay.md`.
- **`pipeline-3d-blender`:** criada skill para exportação glTF (`export_apply=True`, `export_yup=True`), orientação canônica `-Z`/`+Z`, proibição de `surface_material_override` em `.scn`/`.glb` e `godot --headless --import`, com detalhamento em `references/especificacoes-gltf-multimesh.md`.
- **`atualizar-documentacao`:** migrada de `.agent/` para `.agents/skills/atualizar-documentacao/`, movendo a Matriz Roteadora completa de 18 domínios para `references/matriz-documentacao.md`.
- **`publicar-versao`:** migrada de `.agent/` para `.agents/skills/publicar-versao/`, movendo detalhes técnicos de Android SDK, keystores, locks Gradle/OneDrive e Butler CLI para `references/pipeline-deploy-detalhes.md`.
- Removido o diretório legado `.agent/`.

### 3. Documentação Canônica e SemVer
- Atualizados [`docs/05_arquitetura_e_desenvolvimento/ARQUITETURA_DO_PROJETO.md`](../05_arquitetura_e_desenvolvimento/ARQUITETURA_DO_PROJETO.md) e [`docs/PROJETO_GRASS_CUT_BOT.md`](../PROJETO_GRASS_CUT_BOT.md) (incluindo `MAPA_DE_SIMBOLOS.md` no Pilar 5).
- Versão incrementada para `v0.12.224-alpha` (`version/code=1424`) em `scripts/core/game_version.gd`, `project.godot` e `export_presets.cfg`.

---

## Validação
- `AGENTS.md`: **1.725 bytes** (meta ≤ 3.000 bytes atingida; redução de 82,1% sobre 9.660 bytes).
- `GEMINI.md` e `.agent/`: removidos (`Test-Path` = `False`).
- `.agents/skills/`: 4 skills válidas com `SKILL.md` + `references/` verificadas.
- `python tools/build_gd_graph.py --query GameVersion` e sincronização SemVer `0.12.224-alpha` (`1424`) validados.
