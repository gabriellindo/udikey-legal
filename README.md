# UDIkey — documentos legais

Páginas públicas exigidas pelas lojas de aplicativos (Google Play e App Store).

- [Política de Privacidade](https://gabriellindo.github.io/udikey-legal/privacidade.html)
- [Suporte](https://gabriellindo.github.io/udikey-legal/suporte.html)

## De onde vem o texto

O conteúdo NÃO é escrito aqui. Ele é gerado a partir de `constants/privacidade.ts`
do repositório do app, que é a mesma fonte que o app mostra na tela — assim o que
está na loja e o que está no aplicativo nunca se desencontram.

Para atualizar depois de mudar o texto no app:

    node scripts/gerar-politica-html.cjs > privacidade.html
    node scripts/gerar-suporte-html.cjs  > suporte.html

e republique este repositório.

## Por que este repositório existe

Em 15/08/2026 o Google recusou uma atualização com:

> URL provided https://udikey.com/privacidade does not link to a valid privacy policy page

Aquela URL redireciona para o site de marketing, que não tem a política. Enquanto o
site oficial não ganha uma página `/privacidade`, é este endereço que fica declarado
na ficha da Play Store.
