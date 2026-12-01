---
name: gameplay-e-arquitetura
description: >-
  Guardrails obrigatórios de gameplay, física 3D, botânica, HUD, controles touch e game feel do Grass Cut Bot. Use ao editar scripts ou cenas de cortador, vegetação, obstáculos, controles, câmera, HUD, modais ou fases.
---

# Guardrails de Gameplay & Arquitetura: Grass Cut Bot 🌿🤖

Aplique estes guardrails invariantes sempre que editar entidades, fases, HUD ou controles:

1. **Camadas de Física 3D (Layers 1–4):**
   - `Layer 1`: Terreno/Limites (`layer=1`) | `Layer 2`: Cortador (`layer=2`, `mask=1|8`)
   - `Layer 3`: Vegetação (`layer=4`, `mask=0`) | `Layer 4`: Obstáculos/Rochas (`layer=8`, `mask=0`)
2. **Corte Radial Omnidirecional:** Corte exclusivo por contato radial (`Area3D` com raio dinâmico via `UpgradeManager`), sem depender de frente/ré fixa.
3. **Controles One-Thumb:** Joystick flutuante ancorado na metade inferior da tela com deadzone central e fallback mouse/teclado no PC.
4. **Estilo Low Poly Fosco & 60 FPS:** Materiais com `roughness = 0.85 ~ 0.95`, cores sólidas vibrantes e malhas/partículas leves para 60 FPS no Android.
5. **Game Feel & Haptics:** Cortes disparam `Input.vibrate_handheld(15)` e partículas em arco; choques com rochas geram recuo (knockback), faíscas e impacto seco.
6. **Modais com Process Mode Always:** HUD raiz e modais de pausa/vitória/derrota usam `process_mode = PROCESS_MODE_ALWAYS` (Node 3) com `get_tree().paused = true`.
7. **Botânica 100% Individual:** Nunca unifique espécies em chaves genéricas (`"grass"`, `"flower"`). Declare cada variedade explicitamente (`grass_green`, `grass_yellow`, `grass_blue`, etc.) nas fases, HUD, `PlantDatabase` e geradores.
8. **Imutabilidade de Metas Concluídas (Top HUD):** Ao zerar (`remaining <= 0`), o card entra permanentemente em `is_completed = true` (`"OK"`) e nunca volta a exibir números em cortes excedentes.

Para detalhes completos de constantes, tabelas e links de documentação por subsistema, leia [guardrails-gameplay.md](./references/guardrails-gameplay.md).
