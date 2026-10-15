# Funcionalidades documentadas

## Protótipo navegável F3

RF-0001 registra o fluxo demonstrativo. O teste de smoke verifica a navegação local do protótipo; ele não é teste de aceite do MVP.

A página de protótipo permite abrir uma demonstração de leitura, recolher o índice, alternar tema e tamanho e experimentar a seleção de PDF. Esses controles demonstram a interface; o PDF ainda não é interpretado no protótipo.

### Finalidade
Demonstrar os fluxos visuais aprovados antes da implementação da extensão.

### Atores
Pessoa interessada em ler páginas longas e PDFs num navegador Chromium.

### Pré-condições
Abrir `prototype/index.html` num navegador compatível com HTML, CSS e JavaScript.

### Fluxo principal
A pessoa abre o protótipo, escolhe a demonstração e experimenta os controles visuais.

### Validações
O smoke test confirma a navegação e as mudanças visuais locais do protótipo.

### Alternativas e erros
O botão de falha simulada explica que a extração ainda não ocorreu no protótipo.

### Permissões
O protótipo estático não solicita permissões, não acessa rede nem salva dados do navegador.

### Resultados
O fluxo visual pode ser revisado sem representar uma entrega funcional do produto.

## RF-0002 — Leitura local de páginas

A extensão Chromium ativa o leitor sob ação do usuário, extrai o artigo da aba autorizada, sanitiza a cópia e apresenta títulos, listas e tabelas em um painel isolado. Inclui tema claro/sépia, fonte, tamanho de 14–32 px, largura, entrelinha, alinhamento, índice, estimativa/progresso e rolagem automática ajustável.

### Finalidade
Permitir ler páginas longas sem decoração e adaptar a apresentação às preferências locais.

### Atores
Pessoa leitora numa aba comum de navegador Chromium.

### Pré-condições
Uma página HTTP ou HTTPS está aberta e a pessoa aciona o popup, o atalho ou o menu de contexto.

### Fluxo principal
O service worker injeta sob demanda o script local, extrai e sanitiza o artigo e apresenta os controles no Shadow DOM.

### Validações
CA-01 a CA-05 verificam extração, segurança, preferências locais, controles, índice, progresso e rolagem acessível.

### Alternativas e erros
Quando a página não contém artigo legível, o leitor mostra uma mensagem temporária e não persiste o conteúdo.

### Permissões
A ativação manual usa `activeTab` e `scripting`; o manifesto distribuível não pede host permission ampla.

### Resultados
A leitura e suas preferências ficam no dispositivo; PDFs, idiomas e ZIP final seguem na tarefa #20.
