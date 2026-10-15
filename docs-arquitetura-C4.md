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
    Container(ui, "UI da extensão", "TypeScript, HTML e CSS", "Popup e leitor isolado em Shadow DOM")
    Container(worker, "Service worker", "WXT e APIs Chromium", "Atalho, menu de contexto e injeção sob demanda")
    Container(content, "Script de conteúdo", "Readability e DOMPurify", "Lê a aba autorizada, extrai e higieniza o artigo localmente")
    Container(pdf, "Leitor PDF local", "PDF.js", "Interpreta arquivo escolhido localmente")
    ContainerDb(prefs, "Preferências", "chrome.storage.local", "Somente preferências e sites automáticos")
  }
  Rel(usuario, ui, "Controla leitura")
  Rel(ui, worker, "Solicita ativação")
  Rel(worker, content, "Injeta o script empacotado após ação explícita")
  Rel(usuario, pdf, "Seleciona arquivo local")
  Rel(ui, prefs, "Lê e grava opções")
```

## Acesso a páginas

O manifesto pede `activeTab`, `scripting` e `contextMenus`; não declara acesso permanente a todos os sites. O service worker injeta o script de conteúdo empacotado somente na aba que a pessoa escolheu pelo popup, atalho ou menu de contexto. A lista opcional de sites automáticos será tratada pelas permissões opcionais quando essa tarefa for implementada.

O script clona o documento da aba, extrai o artigo com Readability e sanitiza o HTML com DOMPurify antes de inseri-lo em Shadow DOM. A interface não executa scripts da página e remove atributos de evento e origens remotas de recursos. A aba original fica inerte e fora da árvore acessível enquanto o leitor está aberto; fechar o leitor restaura seus atributos anteriores.

Não há backend, banco remoto nem canal de telemetria. O conteúdo dos textos é tratado em memória; somente preferências e lista de sites automáticos persistem no armazenamento local do navegador.
