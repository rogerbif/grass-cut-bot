# Especificações Técnicas: glTF, Pivôs e MultiMesh

## 1. Modificadores e Pivôs no Blender
- **Modificadores `Mirror`:** Exportar sem `export_apply=True` descarta a metade espelhada no `.glb`.
- **Compensação de Pivô:** Ao ajustar pivôs anatômicos em peças espelhadas, mantenha o centro de simetria no eixo $X=0$ ou compense os vértices no sentido oposto (`v.co -= offset`) para não deslocar a geometria de mundo no Godot.

## 2. Descarte de Overrides em `.scn` (Android APK)
- Ao compilar cenas para `.scn` durante o export mobile, a Godot 4 descarta silenciosamente `surface_material_override` definidos no `.tscn` sobre sub-nós importados de `.glb`.
- Para `MultiMeshInstance3D`, `SurfaceTool` e malhas combinadas:
  1. Garanta no Blender que o material base utilize albedo neutro/branco (defesa em profundidade).
  2. Injete os materiais `.tres` canônicos via código em GDScript a partir de dicionários/recursos pré-carregados (ex.: `FLOWER_MATERIALS`, `GRASS_MATERIALS`, `PlantDatabase`).

## 3. Documentação Canônica Relacionada
- [`docs/01_visao_geral_e_gdd/DIRECAO_DE_ARTE_E_VISUAL.md`](../../../../docs/01_visao_geral_e_gdd/DIRECAO_DE_ARTE_E_VISUAL.md)
- [`docs/02_entidades_e_mecanicas/SISTEMA_DE_OBSTACULOS_E_TERRENO.md`](../../../../docs/02_entidades_e_mecanicas/SISTEMA_DE_OBSTACULOS_E_TERRENO.md)
- [`docs/02_entidades_e_mecanicas/SISTEMA_DE_VEGETACAO.md`](../../../../docs/02_entidades_e_mecanicas/SISTEMA_DE_VEGETACAO.md)
