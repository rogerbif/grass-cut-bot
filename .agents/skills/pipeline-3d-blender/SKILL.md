---
name: pipeline-3d-blender
description: >-
  Pipeline obrigatório Blender -> Godot 4 para modelos 3D (.glb), tiles de terreno, vegetação MultiMesh e materiais. Use ao criar, editar, exportar ou reimportar modelos .glb, scripts Blender ou materiais de malhas glTF.
---

# Pipeline 3D Blender → Godot 4 (.glb & MultiMesh) 🎨🧱

Siga estritamente este checklist ao lidar com modelos `.glb` e materiais 3D:

1. **Exportação glTF no Blender:**
   - Exporte sempre com `export_apply=True` e `export_yup=True`.
   - Em peças simétricas/espelhadas, mantenha o pivô de simetria em $X=0$ (ou compense os vértices no sentido oposto).
2. **Orientação Canônica de Tiles 3D (`rot = 0`):**
   - Face externa / falésia (mar): aponta sempre para o **Norte** (`-Z` no Godot / `-Y` no Blender).
   - Face interna plana de grama (conexão com vizinhos): aponta para o **Sul** (`+Z` no Godot / `+Y` no Blender).
3. **Imunidade de Materiais em glTF & MultiMesh:**
   - **Nunca** dependa de `surface_material_override` em arquivos `.tscn` para filhos herdados de `.glb` (o exportador binário descarta ao compilar `.scn` no APK).
   - Injete materiais canônicos programaticamente em GDScript e mantenha albedo base neutro/branco no Blender.
4. **Reimportação Atômica Obrigatória:**
   - Após criar ou sobrescrever qualquer `.glb`, execute no terminal antes de testar:
     ```powershell
     godot --headless --import
     ```

Para detalhes de compensação de vértices e dicionários canônicos de materiais, leia [especificacoes-gltf-multimesh.md](./references/especificacoes-gltf-multimesh.md).
