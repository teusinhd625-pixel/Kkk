# Urban Night 3D — Android

Projeto Android WebView que empacota o jogo 3D em `app/src/main/assets/index.html`.

## Gerar APK usando GitHub (sem instalar Android Studio)

1. Entre no GitHub e crie um repositório chamado `UrbanNight3D`.
2. Extraia este ZIP e envie **todos os arquivos e pastas** para a raiz do repositório.
3. Abra a aba **Actions** do repositório.
4. Se aparecer, habilite GitHub Actions e permita os workflows.
5. O workflow `Build Urban Night 3D APK` roda automaticamente ao enviar para `main`.
   Também pode abrir o workflow e tocar em **Run workflow**.
6. Quando terminar com sucesso, abra a execução e baixe o artefato
   **UrbanNight3D-debug-apk** na seção Artifacts.
7. Extraia o ZIP baixado e instale `app-debug.apk` no Android. Se solicitado,
   permita instalação desta fonte.

## Observação
O jogo usa Three.js por CDN; portanto, precisa de internet para carregar a biblioteca 3D.
Este é um APK de teste (debug), não assinado para publicação na Play Store.
