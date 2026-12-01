# Referência Detalhada de Gameplay e Arquitetura

## 1. Matriz de Camadas de Física 3D (`project.godot`)

| Camada | Nome | `collision_layer` | `collision_mask` | Uso |
| :--- | :--- | :--- | :--- | :--- |
| **Layer 1** | `Ground & Limits` | `1` | `0` | Ilha e barreiras costeiras invisíveis |
| **Layer 2** | `Cutter` | `2` | `1 \| 8` | Corpo rígido do cortador (`CharacterBody3D`) |
| **Layer 3** | `Vegetation` | `4` | `0` | Vegetação (corte radial monitorado pela lâmina) |
| **Layer 4** | `Obstacles` | `8` | `0` | Rochas e obstáculos sólidos (choque/ricochete) |

## 2. Botânica Individual Obrigatória
- É estritamente proibido unificar variedades em `"grass"` ou `"flower"` em JSONs de fases, HUD, `PlantDatabase` ou geradores.
- Variedades de grama devem usar chaves explícitas: `grass_green`, `grass_yellow`, `grass_blue`, `grass_purple`, `grass_red`, `grass_white`, `grass_black`.
- Trigo e flores usam suas respectivas chaves específicas registradas em `data/species/*.tres`.

## 3. Estado Permanente de Meta Concluída no Top HUD
Quando `remaining <= 0`:
- `is_completed = true`
- Texto exibido: `"OK"`
- Modulate: `Color(0.22, 1.0, 0.48)`
- Moldura: `badge_goal_done_bg.svg`
- Cortes subsequentes da mesma espécie **nunca** devem sobrescrever o card com `"0"` ou outros números.

## 4. Documentação Canônica Relacionada
- [`docs/01_visao_geral_e_gdd/GDD_OFICIAL.md`](../../../../docs/01_visao_geral_e_gdd/GDD_OFICIAL.md)
- [`docs/02_entidades_e_mecanicas/SISTEMA_DO_CORTADOR.md`](../../../../docs/02_entidades_e_mecanicas/SISTEMA_DO_CORTADOR.md)
- [`docs/02_entidades_e_mecanicas/SISTEMA_DE_VEGETACAO.md`](../../../../docs/02_entidades_e_mecanicas/SISTEMA_DE_VEGETACAO.md)
- [`docs/02_entidades_e_mecanicas/SISTEMA_DE_OBSTACULOS_E_TERRENO.md`](../../../../docs/02_entidades_e_mecanicas/SISTEMA_DE_OBSTACULOS_E_TERRENO.md)
- [`docs/04_sistemas_e_gameplay/SISTEMA_DE_CONTROLES_TOUCH.md`](../../../../docs/04_sistemas_e_gameplay/SISTEMA_DE_CONTROLES_TOUCH.md)
- [`docs/04_sistemas_e_gameplay/SISTEMA_DE_INTERFACE_HUD.md`](../../../../docs/04_sistemas_e_gameplay/SISTEMA_DE_INTERFACE_HUD.md)
- [`docs/04_sistemas_e_gameplay/GAME_FEEL_E_HAPTICS.md`](../../../../docs/04_sistemas_e_gameplay/GAME_FEEL_E_HAPTICS.md)
