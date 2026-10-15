# Pesquisa F2 — Stack de extensão Chromium

> Pesquisa em fontes primárias oficiais e registro npm em 15/10/2026. Seleção documentada conforme delegação do dono registrada na issue F2.

## Alternativas

| Opção | Benefícios | Custos e riscos |
| --- | --- | --- |
| WXT + TypeScript + DOM nativo | Suporte oficial a Chromium/Manifest V3, estrutura e empacotamento ZIP; DOM nativo evita framework adicional. WXT 0.21.4, MIT. | Node >=22.13; nova ferramenta de build. |
| Plasmo + React + TypeScript | SDK integrado para entrypoints e fluxo de desenvolvimento; MIT. | README oficial diz que continua alpha e alerta a mudanças entre versões. |
| Vite + TypeScript + APIs Chromium | Menor camada de abstração e controle direto do Manifest V3. | Mais código de infraestrutura próprio para scripts, manifest, permissões e ZIP; maior custo de manutenção. |

## Dependências escolhidas

Versões estáveis observadas no npm em 15/10/2026: WXT 0.21.4 (MIT), TypeScript 7.0.2 (Apache-2.0), Readability 0.6.0 (Apache-2.0), DOMPurify 3.4.17 (MPL-2.0 ou Apache-2.0), PDF.js `pdfjs-dist` 6.4.299 (Apache-2.0). Licenças devem acompanhar o pacote e ser verificadas no lockfile antes da distribuição.

Readability recomenda sanitização quando a saída vem de conteúdo não confiável; DOMPurify será aplicado antes de inserir HTML. PDF.js expõe camada display própria para interpretar PDFs e pode usar o worker distribuído localmente pelo pacote. Não usar CDN ou código remoto.

## Permissões e limites

`activeTab` dá acesso temporário à aba após gesto do usuário e pode substituir host permissions amplas. `optional_host_permissions` permite pedir origem quando o usuário habilitar ativação automática naquele site. Evitar `<all_urls>` como permissão obrigatória. Para documentos locais, usar seletor de arquivo e passar bytes ao PDF.js; acesso direto a `file://` exige habilitação manual do usuário no navegador. MV3 proíbe código remoto e o service worker encerra quando ocioso, então estado persistente de preferências vai a `chrome.storage.local`.

## Construção e custo

WXT `zip --browser chrome` gera ZIP Chromium; para teste local, carregar a pasta de build com modo de desenvolvedor e “Load unpacked”. Nenhuma hospedagem é necessária; custo mensal previsto R$0. A distribuição em loja e taxas não fazem parte desta saída.

## Fontes primárias

- https://wxt.dev/ (versão 0.21.4, navegadores suportados, TypeScript, ZIP, licença)
- https://wxt.dev/api/cli/wxt-zip (comando e opções `wxt zip`)
- https://github.com/PlasmoHQ/plasmo (licença e aviso alpha)
- https://developer.chrome.com/docs/extensions/develop/security-privacy/user-privacy (activeTab, permissões mínimas e opcionais)
- https://developer.chrome.com/docs/extensions/develop/concepts/match-patterns (origens e file URL)
- https://developer.chrome.com/docs/extensions/develop/migrate/what-is-mv3 (Manifest V3)
- https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle (ciclo de vida do service worker)
- https://developer.chrome.com/docs/extensions/get-started/tutorial/hello-world (instalação local)
- https://github.com/mozilla/readability (recomendação de sanitizer)
- https://mozilla.github.io/pdf.js/getting_started/ (camadas Core, Display, Viewer)
- https://www.npmjs.com/package/wxt, https://www.npmjs.com/package/typescript, https://www.npmjs.com/package/@mozilla/readability, https://www.npmjs.com/package/dompurify, https://www.npmjs.com/package/pdfjs-dist (versões e licenças observadas)
