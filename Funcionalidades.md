# Funcionalidades documentadas

## Protótipo navegável F3

RF-0001 registra este fluxo demonstrativo. O teste de smoke verifica a navegação local do protótipo; ele não é teste de aceite do MVP.

A página de protótipo permite abrir uma demonstração de leitura, recolher o índice, alternar tema e tamanho e experimentar a seleção de PDF. Esses controles demonstram a interface; o PDF ainda não é interpretado neste protótipo.

### Finalidade
Mostrar e validar os fluxos principais de leitura antes da implementação funcional da extensão.

### Atores
Pessoa interessada em ler páginas longas e PDFs em um navegador Chromium.

### Pré-condições
Abrir `prototype/index.html` num navegador com suporte a HTML, CSS e JavaScript.

### Fluxo principal
A pessoa abre o protótipo, escolhe Abrir demonstração e experimenta os controles visuais da barra de leitura.

### Validações
Os controles de demonstração abrem o leitor e alternam estados visuais; a escolha de arquivo só confirma que um PDF foi selecionado.

### Alternativas e erros
O botão Simular falha mostra a mensagem de que a extração não encontrou conteúdo principal e sugere alternativas.

### Permissões
O protótipo é um arquivo local estático; não solicita permissões e não acessa rede ou armazenamento do navegador.

### Resultados
A navegação e os estados principais ficam demonstráveis para revisão visual. A funcionalidade do produto permanece em implementação.

## MVP planejado

As funções definidas nas RN-0001 a RN-0004 ainda não são consideradas entregues. A matriz será ligada aos módulos e testes reais após cada tarefa implementadora.
