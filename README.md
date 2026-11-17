# Bar da Broduei - CIPP (Android)

Projeto Android nativo que abre o sistema publicado no Base44 em uma WebView e solicita a permissão de câmera do Android quando o site pede acesso à câmera via `getUserMedia`.

- Aplicativo: Bar da Broduei - CIPP
- URL: https://bardabroduei-ponto.base44.app
- Application ID: `br.com.bardabroduei.cipp`
- Permissões: Internet e câmera
- Versão inicial: 1.0.0

## Como gerar o APK

1. Instale o Android Studio em um computador.
2. Abra a pasta `BarDaBrodueiCIPP-Android` no Android Studio.
3. Aceite a sincronização do Gradle e instale o Android SDK 35 se solicitado.
4. Conecte um celular Android para testar a câmera (ou use um emulador para testar a abertura).
5. No menu **Build > Build Bundle(s) / APK(s) > Build APK(s)**.
6. O APK de teste será gerado em `app/build/outputs/apk/debug/app-debug.apk`.

Para distribuir à equipe, o APK debug pode ser instalado diretamente, mas para atualizações organizadas e distribuição de longo prazo é recomendado gerar uma versão release assinada com uma chave privada da empresa e guardar essa chave em segurança. Todos os celulares devem receber a mesma versão assinada para que as atualizações sejam instaladas por cima.

## Observações importantes

- A primeira utilização da câmera deve exibir o pedido de permissão do Android. O funcionário precisa permitir o acesso.
- O site precisa continuar usando HTTPS e solicitar a câmera pelo navegador (por exemplo, `getUserMedia`).
- Este pacote ainda precisa ser compilado e testado em um aparelho Android real. A câmera não foi validada neste ambiente.
- O aplicativo carrega o sistema online; é necessária conexão com a internet. Alterações publicadas no Base44 aparecem sem reinstalar o APK.
