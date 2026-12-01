---
name: publicar-versao
description: >-
  Automatiza o processo completo de subir uma nova versão do Grass Cut Bot simultaneamente para o Google Play Console (Android AAB) e itch.io (Web HTML5). Executa bump de versão SemVer, compilação de AAB e Web, upload via Google Play API / Butler CLI e sincronização com o GitHub.
---

# Publicação Automatizada: Grass Cut Bot 🚀🤖

Use esta skill quando o usuário pedir para publicar/subir uma nova versão ou atualização (`/publicar-versao`, `/publicar-atualizacao`, Google Play e/ou itch.io).

## 1. Escopo & Plataformas
- **Padrão (`-Target All`):** publica **simultaneamente** no Google Play Console (`.aab`) e itch.io (`bifgames/grass-cut-bot:html5`).
- **Destinos específicos:** `All`, `GooglePlay` ou `Itch`.
- **Faixa Google Play:** `internal` (padrão) ou `alpha`.
- **Bump padrão:** `Patch` (+1) ou `Minor` (novos subsistemas).

## 2. Disparo do Script
```powershell
# Deploy duplo padrão (Android + itch.io):
.\publish.ps1 -Bump Patch -Track internal -NotesPt "Novidades..." -NotesEn "What's new..."

# Apenas uma plataforma:
.\publish.ps1 -Target GooglePlay -Bump Patch -Track internal -NotesPt "..." -NotesEn "..."
.\publish.ps1 -Target Itch -Bump Patch
```

## 3. Apresentação Obrigatória ao Usuário
Confirme a versão gerada, os destinos publicados e exiba as release notes nas tags:
```html
<pt-BR>
Notas da versão em português
</pt-BR>

<en-US>
Release notes in English
</en-US>
```

Para detalhes internos de SDK, keystores, Gradle/OneDrive e scripts auxiliares, consulte [pipeline-deploy-detalhes.md](./references/pipeline-deploy-detalhes.md).
