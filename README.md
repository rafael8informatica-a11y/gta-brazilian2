# GTA Brazilian

Jogo 3D de mundo aberto (three.js) empacotado como app Android offline (WebView).

## Como gerar o APK sem Android Studio
1. Envie todos os arquivos deste projeto para um repositório no GitHub.
2. Abra a aba **Actions** > **Build APK** > **Run workflow** (também roda sozinho a cada push).
3. Ao terminar, baixe o artefato **GTA-Brazilian-APK** (contém `app-debug.apk`) e instale no celular.

## Controles
Botões na tela (celular) ou teclado: W/S, A/D, Espaço, F (entrar/sair do carro), C (câmera), Shift (correr).

## Modelos 3D (pasta app/src/main/assets/www/models)
ferrari.glb (carros), Soldier.glb, Xbot.glb, CesiumMan.glb (pessoas animadas) — vêm dos exemplos do three.js e do repositório
KhronosGroup/glTF-Sample-Models. Confira as licenças de cada modelo antes de publicar o app em loja.
Se algum arquivo faltar, o jogo usa modelos simples no lugar e continua funcionando.
