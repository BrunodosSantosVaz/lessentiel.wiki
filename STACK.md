# L’Essentiel — Stack

> Decisão F2 autorizada pelo dono em 15/10/2026: as aprovações necessárias até um pacote local compilado para teste foram delegadas ao agente. Consulte ADR-0001 para opções, fontes e consequências.

## Resumo da decisão

Extensão Chromium Manifest V3 em TypeScript, construída com WXT e interfaces em DOM nativo dentro de Shadow DOM. Readability extrai páginas, DOMPurify higieniza HTML não confiável e PDF.js interpreta PDFs locais. O produto é empacotado em ZIP universal para instalação manual no navegador; sem backend ou custo de hospedagem.

## Linguagens, frameworks e versões

| Item | Escolha | Versão |
| --- | --- | --- |
| Linguagem | TypeScript | 7.0.2 |
| Framework de extensão/build | WXT | 0.21.4 |
| Interface | DOM nativo, HTML e CSS isolados em Shadow DOM | APIs web |
| Gerenciador de pacotes | npm | 11.x |
| Runtime de desenvolvimento | Node.js | 22.13+ (recomendado Node 24 LTS) |

## Banco de dados

Não há banco. `chrome.storage.local` guarda somente preferências e a lista de sites automáticos no dispositivo. Texto de página/PDF é transitório e não deve ser persistido nem transmitido.

## Tipo de entrega e alvo

Perfil `compiled`, sistema `universal`: ZIP da extensão Chromium. Instalação de teste por `Load unpacked` no Edge, Brave ou Chrome. A extensão também está publicada na [Chrome Web Store](https://chromewebstore.google.com/detail/l%E2%80%99essentiel/fcenhpjbliogldghnalpcnibefemhdof); a instalação manual continua disponível para testes.

## Arquitetura

```mermaid
C4Container
  title Contêineres — L’Essentiel
  Person(usuario, "Leitor")
  System_Boundary(extensao, "Extensão local Chromium MV3") {
    Container(ui, "UI da extensão", "TypeScript, HTML, CSS", "Popup, toolbar e leitor isolados em Shadow DOM")
    Container(worker, "Service worker", "WXT e APIs Chromium", "Atalhos, menu de contexto, permissões e ciclo de vida")
    Container(content, "Content scripts", "Readability + DOMPurify", "Extrai e sanitiza conteúdo da aba com ação explícita")
    Container(pdf, "Leitor de PDF local", "PDF.js", "Interpreta PDF escolhido localmente")
    ContainerDb(prefs, "Preferências", "chrome.storage.local", "Preferências e sites automáticos neste dispositivo")
  }
  Rel(usuario, ui, "Controla leitura")
  Rel(ui, worker, "Mensagens da extensão")
  Rel(worker, content, "Injeta após ação ou permissão")
  Rel(usuario, pdf, "Seleciona arquivo local")
  Rel(ui, prefs, "Lê e grava opções")
```

| Camada | Pasta | Pode depender de |
| --- | --- | --- |
| Domínio | `src/domain/` | nada |
| Aplicação | `src/application/` | domínio |
| Infraestrutura | `src/platform/` | aplicação e domínio |
| Interface/entrypoints | `entrypoints/` | aplicação, domínio e infraestrutura |

## Ferramentas de qualidade

| Para quê | Ferramenta | Comando |
| --- | --- | --- |
| Testes unitários | Vitest | `npm test` |
| Testes de aceite | Playwright (navegador Chromium) | `npm run test:acceptance` |
| Lint e formatação | Oxlint (JavaScript/TypeScript) e Oxfmt | `npm run lint` verifica lint e formato |
| Tipos | TypeScript | `npm run typecheck` |
| Arquitetura | Script de limites e verificações de imports | `npm run test:architecture` |
| Cobertura | Vitest V8 | `npm run test:coverage` |
| Build | WXT | `npm run build` |
| Pacote instalável | WXT ZIP para Chrome MV3 | `npm run package` |

## Cobertura mínima

80% nas camadas de domínio e aplicação.

## Configuração da esteira

<!-- bb:config:inicio -->
<!-- Configuração de entrega e zonas sensíveis correspondente a bigbang.toml (F2). -->
**Perfil de entrega:** `compiled`

**Caminhos do artefato** (mudança aqui exige release):
- `entrypoints/**`
- `src/**`
- `public/**`
- `wxt.config.ts`
- `package.json`
- `package-lock.json`
- `tsconfig.json`

**Zonas sensíveis** (revisão humana):
- `entrypoints/**`
- `src/**`
- `wxt.config.ts`
- Sempre: `.github/**`, `tests/aceite/**`, `.bigbang-docs.json` e os arquivos de dependência da stack.
<!-- bb:config:fim -->

## Dependências de execução permitidas

<!-- bb:dependencias:inicio -->
| Pacote | Ecossistema | Faixa de versão | Para quê | ADR |
| --- | --- | --- | --- | --- |
| `@mozilla/readability` | npm | 0.6.x | Extração local de conteúdo principal | ADR-0001 |
| `dompurify` | npm | 3.4.x | Sanitização de HTML extraído antes de renderizar | ADR-0001 |
| `pdfjs-dist` | npm | 6.4.x | Leitura de PDFs locais com texto selecionável | ADR-0001 |
<!-- bb:dependencias:fim -->

## Histórico de mudanças

| Data | O que mudou | ADR |
| --- | --- | --- |
| 2026-10-15 | Stack inicial para extensão local-first e pacote de teste universal | ADR-0001 |

## Rebranding e candidata #40
Pacote npm: lessentiel. A stack e suas dependências permanecem inalteradas. O build universal da candidata usa npm run package:test para habilitar o leitor no artefato de homologação, com MLA_TEST_MODE=false e sem os hosts HTTP de teste. O manifesto inclui version_name com o sufixo -rc.N quando BB_RC está definido pela esteira. A versão estável/produção não está sendo publicada; QA humano e os bloqueios de produção permanecem obrigatórios.
