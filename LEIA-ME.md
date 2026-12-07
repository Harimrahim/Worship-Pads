# Worship Pads: gerar o APK

1. Crie um repositório novo no GitHub (pode ser privado).
2. Envie todos os arquivos desta pasta (Add file > Upload files).
   A pasta .github fica oculta em alguns gerenciadores de arquivos.
   Se ela não subir, crie o arquivo pelo site: Add file > Create new file,
   digite o nome .github/workflows/build.yml e cole o conteúdo do build.yml.
3. Abra a aba Actions > "Gerar APK" > Run workflow. Leva uns 5 a 8 minutos.
4. Quando terminar, abra a execução e baixe "worship-pads-apk" (um zip com app-debug.apk).
5. No celular, extraia o zip, toque no APK e permita "instalar apps desconhecidos" se pedir.

O app fica em www/index.html. Para atualizar, troque esse arquivo e rode o workflow de novo.
