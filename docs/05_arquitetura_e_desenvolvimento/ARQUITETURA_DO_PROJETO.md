# Arquitetura do Projeto Godot 4 🏗️📐

Este documento descreve a organização modular de diretórios, a hierarquia de cenas e a distribuição de responsabilidades técnicas em **Grass Cut Bot**.

---

## 1. Organização de Diretórios

O projeto adota uma estrutura desacoplada por tipo e domínio:

```
grass-cut-bot/
├── .agents/                   # Skills modulares (Progressive Disclosure: SKILL.md + references/)
│   └── skills/
│       ├── atualizar-documentacao/
│       ├── gameplay-e-arquitetura/
│       ├── pipeline-3d-blender/
│       └── publicar-versao/
├── assets/                    # Modelos 3D, texturas, áudios e identidade visual
│   ├── audio/                 # Trilhas musicais (music/) e efeitos sonoros (sfx/)
│   ├── brand/                 # Ícones comerciais e adaptive icons (1024, 512, 432, 192px)
│   ├── models/                # Modelos oficiais glTF (.glb)
│   │   ├── grass_bot.glb      # Modelo oficial do robô (com visor de tela LED) e lâminas
│   │   ├── terrain_tileset.glb# Biblioteca mestre de tiles e props de terreno
│   │   ├── rock.glb           # Modelo low poly oficial de rocha sólida
│   │   └── tiles/             # Modelos unitários (.glb) aplicados no Editor de Fases
│   └── textures/              # Texturas, mapas e atlas
│       └── cutter/            # eyes_atlas.svg (Atlas vetorial das 10 expressões de LED)
├── shaders/                   # Shaders espaciais (.gdshader) e materiais (.tres)
│   ├── eye_display.gdshader   # Shader do display de LED com scanlines e piscar procedural
│   ├── interactive_grass.gdshader # Shader de balanço e gradiente da vegetação
│   ├── toon_water.gdshader    # Shader procedural do oceano turquesa estilizado
│   ├── coastal_foam.gdshader  # Shader de espuma costeira 2D minimalista em curva
│   └── teleport_effect.gdshader # Shader de desintegração e materialização de teleporte
├── docs/                      # Hub Central da Wiki e documentação técnica canônica
│   ├── .gdignore              # Instrução para Godot ignorar a pasta
│   ├── 01_visao_geral_e_gdd/
│   ├── 02_entidades_e_mecanicas/
│   ├── 03_level_design_e_fases/
│   ├── 04_sistemas_e_gameplay/
│   ├── 05_arquitetura_e_desenvolvimento/
│   │   └── MAPA_DE_SIMBOLOS.md # Grafo de símbolos .gd/.tscn (gerado por tools/build_gd_graph.py)
│   ├── historico_melhorias/   # Changelog perpétuo com 238+ relatórios técnicos
│   ├── MELHORIAS_FUTURAS.md   # Roadmap de novidades e Bot Arquiteto Mobile
│   └── PROJETO_GRASS_CUT_BOT.md # Hub mestre dos 5 Pilares
├── data/                      # Dados serializados e recursos Data-Driven do jogo
│   ├── levels/                # Fases em formato JSON v3/v4 (level_01.json a level_40.json)
│   ├── obstacles/             # Recursos ObstacleData (.tres) para catálogo data-driven de rochas
│   ├── species/               # Recursos PlantSpeciesData (.tres) para herbário botânico
│   ├── themes/                # Recursos IslandThemeData (.tres) para biomas e atmosferas
│   └── translations/          # Tabela canônica de i18n (translations.csv -> *.translation)
├── scenes/                    # Cenas montadas (.tscn)
│   ├── cutter/                # Cortador robótico (cutter.tscn)
│   ├── editor/                # Editor de Fases PC Fullscreen e kit de tiles 3D de ilha
│   ├── level/                 # Terrenos, oceano (water_ocean.tscn) e ilhas base
│   ├── menu/                  # Menu Inicial (Hub Principal), Câmera Dual, Abas e Ilhas
│   ├── obstacles/             # Rochas e barreiras (rock.tscn, rock_moss.tscn, etc.)
│   ├── plants/                # Cenas base de vegetação (trigo, flores, grama)
│   ├── ui/                    # Top HUD, joystick virtual, modais de pausa/vitória/derrota
│   └── main.tscn              # Cena mestre de gameplay
├── scripts/                   # Código fonte GDScript (.gd) com tipagem estática e Zero Warnings
│   ├── camera/                # Câmera isométrica com translação pura XZ e camera shake
│   ├── core/                  # Autoloads globais:
│   │   ├── save_manager.gd    # Persistência atômica com backup .bak e estrelas
│   │   ├── audio_manager.gd   # Barramentos Master/Music/SFX e pool polifônico
│   │   ├── game_manager.gd    # Máquina de estados, contadores de tempo e corte
│   │   └── upgrade_manager.gd # Economia de moedas verdes e atributos da oficina
│   ├── cutter/                # cutter.gd e robot_eyes.gd
│   ├── editor/                # Scripts do Editor de Fases PC (autotiler, pincéis, UI)
│   ├── effects/               # Gerenciadores visuais 3D (floating_coin_manager.gd)
│   ├── level/                 # level_controller.gd, level_json_loader.gd e vector_grass_field.gd
│   ├── menu/                  # Scripts do Menu Inicial, câmera dual e navegação de abas
│   ├── obstacles/             # obstacle_database.gd e obstacle_data.gd
│   ├── plants/                # vegetation_grid.gd (MultiMesh GPU), plant.gd e plant_database.gd
│   ├── themes/                # island_theme_data.gd e theme_database.gd
│   ├── tools/                 # Geradores automatizados, bump_version e validadores
│   └── ui/                    # Controladores de HUD, modais e joystick flutuante
├── tools/                     # Ferramentas Python offline (Blender, malhas e build_gd_graph.py)
├── README.md                  # Vitrine oficial do repositório no GitHub
├── AGENTS.md                  # Regras universais enxutas do projeto (Camada 1)
├── GDD.md                     # Ponteiro de referência rápida para o GDD canônico
├── default_bus_layout.tres    # Configuração dos 3 barramentos de áudio da Godot
├── export_presets.cfg         # Configuração de exportação Android APK/AAB e Web (HTML5/Wasm)
├── icon.png                   # Ícone oficial de alta definição
└── project.godot              # Arquivo de configuração central da Godot Engine 4
```

---

## 2. Camadas de Física Padronizadas (Collision Layers)

Configuradas em `project.godot` sob `[layer_names]`:

| Camada | Nome no Projeto | Descrição e Máscaras Típicas |
| :--- | :--- | :--- |
| **Layer 1** | `Ground & Limits` | Terreno da ilha e paredes invisíveis/cercas limítrofes. |
| **Layer 2** | `Cutter` | Corpo rígido do cortador (`CharacterBody3D`). Colide com Layers 1 e 4. |
| **Layer 3** | `Vegetation` | Áreas de corte dos tufos de grama, trigo e flores. Monitoradas pela lâmina. |
| **Layer 4** | `Obstacles` | Obstáculos sólidos como rochas e troncos. Geram choque e ricochete. |

---

## 3. Arquitetura de Autoloads Globais

1. **`SaveManager` (`res://scripts/core/save_manager.gd`):**
   - Camada mestre de persistência em disco (`user://savegame.json`) com escrita atômica e backup (`savegame.bak`).
   - Gerenciamento de fases liberadas, histórico de recordes e avaliação de 1 a 3 estrelas (Star Rating).
   - Persistência e restauração de moedas, níveis de melhoria, preferências de áudio/vibração e idioma ativo (i18n).
2. **`GameManager` (`res://scripts/core/game_manager.gd`):**
   - Estado global da partida (`READY`, `PLAYING`, `PAUSED`, `VICTORY`, `GAME_OVER`).
   - Gerenciamento de tempo decrescente e contagem de metas.
   - Disparo de sinais desacoplados para a UI e sistema de haptics.
3. **`UpgradeManager` (`res://scripts/core/upgrade_manager.gd`):**
   - Carteira persistente de moedas verdes.
   - Níveis de melhoria (Raio, Potência, Velocidade e Multiplicador).
   - Cálculo de custos e emissão de sinais de compra de upgrade.
