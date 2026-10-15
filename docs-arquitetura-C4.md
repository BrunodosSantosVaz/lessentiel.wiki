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

Não há backend, banco remoto nem canal de telemetria. O conteúdo dos textos é tratado em memória; somente tema e controles visuais persistem em `chrome.storage.local`. O índice e a estimativa de 200 palavras por minuto usam o artigo extraído. A rolagem automática usa `requestAnimationFrame`, tem velocidade ajustável e não inicia sob `prefers-reduced-motion`.
