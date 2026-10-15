situacao: implementada-em-pacote-de-teste

# RN-0004 — Idiomas e pacote local

A interface oferece português do Brasil, inglês e espanhol. A preferência de idioma é salva no dispositivo e aplicada ao menu de contexto, ao título da ação, ao leitor de páginas, às preferências e ao fluxo de PDF. O nome da ação e a descrição do atalho seguem também os catálogos de idioma do Chromium.

O ZIP universal é gerado com `npm run package:test` e instala manualmente em navegadores Chromium suportados. Ele não usa conta ou servidor e não transmite o conteúdo lido. No pacote normal, a flag `leitor-avancado` fica desligada até a homologação; o pacote de teste é compilado com a flag ligada.
