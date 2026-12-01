# Detalhes Técnicos do Pipeline de Publicação

## 1. O que `publish.ps1` executa automaticamente
1. **Bump SemVer:** Atualiza `scripts/core/game_version.gd`, `project.godot` e `export_presets.cfg`.
2. **Deploy Google Play (Android AAB):**
   - Script: `scripts/tools/build_android_aab.ps1 -Publish [-Track internal|alpha]` + uploader Node.js `scripts/tools/play_upload/upload.js` (`androidpublisher.googleapis.com`).
   - Requisitos obrigatórios: `targetSdkVersion >= 36` (Android 16) e `minSdkVersion = 24`.
   - Segurança: `play_service_account.json`, `.jks` e `.keystore` devem permanecer estritamente fora do Git (`.gitignore`).
   - Locks no OneDrive/Gradle: contornados com limpeza direta (`rmdir /s /q`) e tarefas `:clean` desabilitadas.
3. **Deploy itch.io (HTML5 / WebAssembly):**
   - Script: `scripts/tools/publish_itch.ps1`.
   - Exporta o preset `grasscutbot_Web` para `build/web/index.html`, remove resíduos `.import` e envia via **Butler CLI** para `bifgames/grass-cut-bot:html5` com `--userversion`.
4. **Git:** Registra commit semântico e executa `git push origin main` (`BypassSandbox: true`).
