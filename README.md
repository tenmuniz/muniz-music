# Muniz Music — canal de atualização

Este repositório existe só para o app Muniz Music saber que existe versão nova.

- `updates.json` é lido pelo app em Configurações → "Baixar atualização do app".
- O APK de cada versão fica nas releases, com o nome que o `apkUrl` aponta.
- O código do app não fica aqui.

Para publicar uma versão nova:

1. no app, subir a versão em `pubspec.yaml`, `lib/constants/version.dart` e `updates.json`;
2. gerar o APK assinado;
3. criar a release com a tag igual à versão e anexar o APK;
4. atualizar `updates.json` na branch `main`.
