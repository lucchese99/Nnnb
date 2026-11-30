# TopazFlow Android

Projeto-base Android usando HTML, CSS, JavaScript e Capacitor, conectado ao sistema web existente:

https://topazflow-app.base44.app

## O que este projeto faz

- Cria a estrutura de um aplicativo Android chamado TopazFlow.
- Abre o sistema web existente dentro do aplicativo usando HTTPS.
- Mantém autenticação, clientes, administradores, pedidos, planos e banco de dados no backend já existente.
- Evita duplicar o sistema ou criar um segundo banco de dados.

## Requisitos

- Node.js LTS e npm
- Android Studio
- Android SDK
- Uma máquina Windows, macOS ou Linux para gerar o APK

## Gerar o projeto Android

Na pasta do projeto:

```bash
npm install
npx cap add android
npx cap sync android
npx cap open android
```

No Android Studio, aguarde a sincronização do Gradle e use **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

## Configuração importante

O endereço do sistema está em `capacitor.config.json`, no campo `server.url`.
Se o endereço oficial do TopazFlow mudar, atualize esse campo.

O domínio precisa permitir que o aplicativo seja aberto e que os fluxos de autenticação funcionem em WebView. Teste login, Google OAuth, Pix, cartão, upload e links de entrega em um aparelho Android real.

## Escopo e limitações

Este pacote é uma integração Android inicial (WebView/Capacitor), não uma reimplementação de todo o backend. Os recursos do cliente e do administrador só estarão disponíveis se já estiverem implementados e autorizados no sistema web TopazFlow.

Não foram inventados endpoints, credenciais, tokens de gateway ou regras de pagamento. Para integrações nativas adicionais, são necessários os contratos/API reais do backend.

## Segurança antes de publicar

- Use HTTPS em todos os serviços.
- Mantenha segredos de gateway somente no backend.
- Valide permissões de administrador no servidor, nunca apenas na interface.
- Configure OAuth para o fluxo Android/WebView ou use autenticação externa compatível.
- Teste políticas de upload, downloads e links externos.
- Publique somente após revisar política de privacidade, termos e requisitos da Google Play.


## Compilação automática pelo GitHub Actions

O workflow `.github/workflows/android-apk.yml` compila um APK de depuração:
- Automaticamente em push para `main` ou `master`.
- Manualmente em **Actions > Build TopazFlow Android APK > Run workflow**.

Quando terminar, baixe `topazflow-debug-apk` na seção **Artifacts** da execução.
Este é um APK de depuração para testes, não uma versão assinada para publicação na Google Play.
