---
name: atualizar-documentacao
description: >-
  Executa a rotina obrigatória de atualização de documentação canônica, grafo de símbolos, histórico de melhorias, Semantic Versioning (SemVer) e sincronização com o GitHub para o projeto Grass Cut Bot. Use ao finalizar refatorações ou implementar novos recursos.
---

# Protocolo de Governança e Documentação: Grass Cut Bot 🌿🤖

Ao finalizar melhorias, fases ou refatorações, execute os 5 passos abaixo:

## 1. Auditoria de Alterações
- Execute `git status` e `git diff` para mapear arquivos criados/alterados.
- Se houver `.glb` alterado, confirme os requisitos da skill `pipeline-3d-blender` e rode `godot --headless --import`.

## 2. Grafo de Símbolos e Atualização Canônica
- Sempre que scripts `.gd` ou cenas `.tscn` mudarem, regenere o mapa de símbolos:
  ```powershell
  python tools/build_gd_graph.py
  ```
- Atualize apenas os docs canônicos afetados na pasta `docs/`. Consulte a tabela completa de domínios em [matriz-documentacao.md](./references/matriz-documentacao.md).
- Atualize [`docs/PROJETO_GRASS_CUT_BOT.md`](../../../docs/PROJETO_GRASS_CUT_BOT.md) se houver novos documentos estruturais.

## 3. Changelog Perpétuo
- Crie `docs/historico_melhorias/<numero_ou_nome>.md` consolidando objetivo, alterações e validação.
- Indexe a entrega em `docs/historico_melhorias/INDICE_MELHORIAS.md`.

## 4. Ciclo Game SemVer
- Incremente a versão conforme o escopo (`PATCH +1` correções/ajustes, `MINOR +1` novos subsistemas/fases, `MAJOR/STAGE` marcos).
- Sincronize em **todos** os 3 arquivos:
  1. `project.godot` (`config/version`)
  2. `export_presets.cfg` (`version/name` e `version/code`)
  3. `scripts/core/game_version.gd` (`MAJOR`, `MINOR`, `PATCH`)

## 5. Validação e Sincronização GitHub
- Valide 0 warnings / checagens aplicáveis e revise `git status`.
- Execute `git add` (seletivo se houver alterações paralelas no working tree), `git commit` semântico e `git push origin main` usando `BypassSandbox: true` (evita lock `.git/index.lock` no OneDrive).
