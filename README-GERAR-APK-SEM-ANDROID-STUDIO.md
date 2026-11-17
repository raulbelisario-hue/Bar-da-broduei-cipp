# Gerar o APK sem instalar Android Studio

Este projeto inclui um fluxo de compilação na nuvem pelo GitHub Actions. Você precisará de uma conta GitHub (gratuita) e de um computador com navegador; não precisa instalar Android Studio.

1. Entre em https://github.com e crie uma conta ou faça login.
2. Crie um repositório novo, por exemplo `BarDaBrodueiCIPP`. Pode deixá-lo **Private**.
3. Extraia o ZIP no computador. Dentro da pasta `BarDaBrodueiCIPP-Android`, selecione e envie todos os arquivos e pastas para a raiz do repositório (incluindo a pasta oculta `.github`).
4. Abra a aba **Actions** do repositório. Se aparecer uma solicitação para habilitar Actions, habilite.
5. O fluxo **Gerar APK Android** será iniciado após o envio para a branch `main`. Também pode executar em **Actions > Gerar APK Android > Run workflow**.
6. Quando terminar com sucesso, abra a execução concluída. Na parte inferior, em **Artifacts**, baixe `BarDaBrodueiCIPP-APK`.
7. Extraia o arquivo baixado: dentro estará `app-debug.apk`. Envie esse APK aos celulares da equipe para instalação. O Android poderá pedir autorização para instalar apps desta fonte.

## Atenção
- Este é um APK de teste (debug), útil para validar a instalação e a câmera. Não é uma versão assinada de distribuição Play Store.
- Teste primeiro em um aparelho Android: entrar, conceder a permissão da câmera e registrar um ponto com foto. O projeto ainda não foi validado em aparelho físico.
- O app depende de internet e carrega `https://bardabroduei-ponto.base44.app`.
- Não compartilhe o arquivo `app-debug.apk` publicamente se o sistema tiver dados internos ou acesso de funcionários.
