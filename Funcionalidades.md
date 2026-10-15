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

## RF-0002 — Extração local de páginas

A primeira fatia funcional do MVP abre o artigo principal numa camada isolada. O conteúdo permanece no dispositivo; CA-01 e CA-02 da RN-0001 estão implementados. Os controles, PDFs, idiomas e pacote final continuam nas tarefas restantes do épico.

### Finalidade
Permitir leitura básica de artigos web sem a decoração da página de origem.

### Atores
Pessoa leitora numa aba comum de navegador Chromium.

### Pré-condições
Uma página HTTP ou HTTPS está aberta e a pessoa aciona o popup, o atalho ou o menu de contexto.

### Fluxo principal
O service worker injeta sob demanda o script local, que clona o documento, extrai o artigo e exibe o conteúdo sanitizado num Shadow DOM.

### Validações
Os testes CA-01 e CA-02 verificam estrutura semântica, desempenho inferior a 300 ms no fixture sintético, ausência de handlers ativos e nenhuma requisição remota gerada pelo leitor.

### Alternativas e erros
Quando a página não contém artigo legível, o leitor mostra uma mensagem temporária e não persiste o conteúdo.

### Permissões
A ativação manual usa `activeTab` e `scripting`; o manifesto distribuível não pede host permission ampla.

### Resultados
A página de origem permanece intacta e volta à árvore acessível quando o leitor é fechado.
