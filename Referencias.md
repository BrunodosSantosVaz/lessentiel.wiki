# Referências e contratos

- [Mozilla Readability](https://github.com/mozilla/readability): extração local do conteúdo principal.
- [DOMPurify](https://github.com/cure53/DOMPurify): sanitização da marcação extraída antes de exibição.
- [PDF.js](https://mozilla.github.io/pdf.js/): interpretação local de PDFs com camada de texto.
- [WXT](https://wxt.dev/): ferramenta de construção de extensões de navegador.
- [Chrome Extensions — Manifest V3](https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3): limites e modelo de extensão Chromium.

As versões aprovadas e as fontes da decisão técnica estão em [[STACK]] e [[docs-pesquisa-f2-stack]].


As famílias Literata, Atkinson Hyperlegible Next e Lexend são distribuídas com os arquivos de licença SIL OFL correspondentes no pacote local: [Literata](https://github.com/googlefonts/literata), [Atkinson Hyperlegible Next](https://github.com/googlefonts/atkinson-hyperlegible-next) e [Lexend](https://github.com/googlefonts/lexend). Os arquivos WOFF2 em Latin e Latin Extended são servidos localmente pela extensão; a interface não consulta serviços externos para carregar fontes.

## Contratos internos

Não há API HTTP pública nem contrato OpenAPI. O popup envia mensagens locais `ACTIVATE_READER`, `OPEN_OPTIONS` e `GET_CONTEXT_MENU_STATUS` ao service worker. O background injeta o leitor na aba ativa autorizada e responde à interface; acesso automático depende de uma origem da lista local e da permissão efetivamente concedida pelo navegador.

As chaves locais são `readerPreferences` e `automaticSites`; consulte [[Inventario-de-dados]] e [[Glossario]]. A flag de compilação é `__READER_ENABLED__`; o adaptador `__mlaTestPermissions` só deve existir sob `MLA_TEST_MODE`. Consulte [[Operacao]] para os perfis de build e [[Aceite-do-MVP]] para a diferença entre o teste de permissão e o consentimento nativo.
