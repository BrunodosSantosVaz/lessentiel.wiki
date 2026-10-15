# Arquitetura — Leitor Limpo

## Contexto

```mermaid
C4Context
  title Contexto — Leitor Limpo
  Person(leitor, "Leitor", "Ativa leitura, ajusta opções e seleciona PDFs locais")
  System(extensao, "Leitor Limpo", "Extensão Chromium MV3 que apresenta texto limpo localmente")
  System_Ext(web, "Página web aberta", "Fonte lida sob ação explícita do usuário")
  Rel(leitor, extensao, "Usa no próprio navegador")
  Rel(extensao, web, "Extrai conteúdo da aba autorizada")
```

## Contêineres

```mermaid
C4Container
  title Contêineres — Leitor Limpo
  Person(usuario, "Leitor")
  System_Boundary(extensao, "Extensão local Chromium MV3") {
    Container(ui, "UI da extensão", "TypeScript, HTML e CSS", "Popup e controles acessíveis no leitor em Shadow DOM")
    Container(worker, "Service worker", "WXT e APIs Chromium", "Atalhos, menu de contexto, permissões e ciclo de vida")
    Container(content, "Content scripts", "Readability e DOMPurify", "Extrai e sanitiza conteúdo da aba autorizada")
    Container(pdf, "Leitor PDF local", "PDF.js", "Interpreta arquivo escolhido localmente")
    ContainerDb(prefs, "Preferências", "chrome.storage.local", "Tema e controles de leitura persistidos localmente")
  }
  Rel(usuario, ui, "Controla leitura")
  Rel(ui, worker, "Mensagens de extensão")
  Rel(worker, content, "Injeta após ação/permissão")
  Rel(usuario, pdf, "Seleciona arquivo local")
  Rel(ui, prefs, "Lê e grava opções")
```

Não há backend, banco remoto nem canal de telemetria. O conteúdo dos textos é tratado em memória; preferências de leitura, idioma e lista de sites automáticos persistem em `chrome.storage.local`. O índice e a estimativa de 200 palavras por minuto usam o artigo extraído. A rolagem automática usa `requestAnimationFrame`, tem velocidade ajustável e não inicia sob `prefers-reduced-motion`.

## Visão arc42 enxuta

| Aspecto | Decisão implementada |
| --- | --- |
| Objetivo e restrições | Leitura local em Chromium MV3, sem conta, servidor ou envio do conteúdo |
| Blocos | Entrypoints WXT, extrator/sanitizador, painel em Shadow DOM e PDF.js/worker local |
| Execução web | Popup/atalho/menu → service worker → injeção na aba autorizada → extração → sanitização → painel |
| Execução PDF | Seletor local → limite de bytes → PDF.js → limite de páginas → texto por página → painel comum |
| Persistência | Preferências e sites em `chrome.storage.local`; permissões de origem geridas pelo navegador |
| Entrega | ZIP universal manual; perfis normal, experimental e testes são diferentes |
| Qualidade | Nove cenários de navegador; tipos, lint, arquitetura, validação documental e scanners |
| Riscos e dívida | Conteúdo hostil, compatibilidade entre navegadores, consentimento nativo ainda manual e ligação da flag ao build |

Contratos internos, dados locais, evidência e operação: [[Referencias]], [[Inventario-de-dados]], [[Aceite-do-MVP]] e [[Operacao]]. Domínio/aplicação ainda não possuem módulos próprios; a cobertura numérica dessas camadas não é evidência sobre o código de plataforma.

A cópia de extração inclui raízes Shadow DOM abertas e slots e preserva metadados/JSON-LD como dados inertes limitados. A sanitização permanece na fronteira de exibição. Limites e testes em [[Correcao-26]]; decisão em [[docs-decisoes-ADR-0002-leitura-componentes]].
