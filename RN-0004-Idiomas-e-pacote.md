situacao: implementada-em-pacote-de-teste

# RN-0004 — Idiomas e pacote local

A interface oferece português do Brasil, inglês e espanhol. A preferência de idioma é salva no dispositivo e aplicada ao menu de contexto, ao título da ação, ao leitor de páginas, às preferências e ao fluxo de PDF. O nome da ação e a descrição do atalho seguem também os catálogos de idioma do Chromium.

O ZIP universal é gerado com `npm run package:test` e instala manualmente em navegadores Chromium suportados. Ele não usa conta ou servidor e não transmite o conteúdo lido. No pacote normal, a flag `leitor-avancado` fica desligada até a homologação; o pacote de teste é compilado com a flag ligada.

## #40 — Identidade e informações do sistema
Manifesto, títulos, menus e telas exibem L’Essentiel em pt-BR/en/es. Preferências contém uma região Sobre localizada com versão do runtime, MIT, autoria, privacidade e links oficiais do projeto lessentiel; salvar idioma conserva os demais ajustes. Ícones locais claros/escuros são fornecidos no pacote; manifesto usa a variante clara. O pacote de candidata inclui version_name -rc.N e o leitor habilitado, sem adaptadores/hosts de testes.
