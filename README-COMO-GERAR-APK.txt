CICLOPE: ÚLTIMO SACRIFÍCIO — KIT ANDROID (.APK)
==============================================

Este pacote contém o jogo completo (www/index.html), os ícones prontos e
a configuração Capacitor + GitHub Actions para gerar um arquivo .apk real.

OPÇÃO 1 — MAIS FÁCIL (SEM PROGRAMAR): PWABuilder
------------------------------------------------
1. Publique este app web em uma URL pública HTTPS.
2. Acesse https://www.pwabuilder.com
3. Cole o link publicado e clique em "Start".
4. Clique em "Package for Stores" -> "Android" -> "Generate Package".
5. Baixe o pacote com o .apk assinado pronto para instalar no celular.

OPÇÃO 2 — COMPILAR .APK NA NUVEM (GRÁTIS, SEM ANDROID STUDIO): GitHub Actions
-----------------------------------------------------------------------------
1. Crie um repositório no GitHub e envie todos os arquivos deste ZIP
   (incluindo a pasta oculta .github/workflows/build-apk.yml).
2. No GitHub, abra a aba "Actions" -> "Build Android APK".
3. Aguarde a execução (leva ~3 minutos).
4. Baixe o artefato "ciclope-ultimo-sacrificio-apk" contendo o app-debug.apk!

OPÇÃO 3 — NO COMPUTADOR: Capacitor + Android Studio
---------------------------------------------------
Requisitos: Node.js 20+ e Android Studio.

Comandos no terminal dentro desta pasta:
  npm install
  npx cap add android
  npx cap sync android
  npx cap open android

No Android Studio:
1. Abra android/app/src/main/AndroidManifest.xml e adicione
   android:screenOrientation="sensorLandscape" na <activity .MainActivity>
   (veja android-snippets/AndroidManifest-landscape.txt).
2. Vá em Build -> Build Bundle(s) / APK(s) -> Build APK(s).
3. O arquivo .apk será gerado em android/app/build/outputs/apk/debug/.
