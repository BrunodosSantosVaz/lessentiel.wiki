# Análise de UI/UX — barra de leitura adaptativa

## Problema e decisão

A barra anterior ocupava várias linhas e mantinha controles extensos competindo com o texto. O pedido do dono define uma linha única, seletores visuais e listas nomeadas quando faltar espaço. A implementação mede o espaço real, sem depender de uma classificação de celular ou desktop.

Índice é o primeiro botão e Fechar permanece no final. O menu Mais opções fica acessível em todas as larguras e reúne ajustes recolhidos e informação de leitura. Controles são movidos preservando os elementos, valores e eventos; não há uma cópia da interface com estado separado.

## Hierarquia e redução progressiva

| Apresentação | Conteúdo |
| --- | --- |
| Completa, quando cabe | Amostras de tema; quatro Aa; Tamanho com número junto do rótulo; A−/A+; largura percentual; entrelinha; alinhamento por ícones; play/velocidade; imprimir |
| Primeira redução | Largura, entrelinha e rolagem/velocidade passam para Mais opções |
| Redução adicional | Fonte, alinhamento e tema passam, progressivamente, a um botão compacto que abre lista com nomes |
| Espaço mínimo | Imprimir e Tamanho também podem entrar em Mais opções; Índice, seletores compactos, Mais e Fechar continuam acessíveis; se necessário outros seletores migram para listas nomeadas no painel |

No Edge 155 Windows, a barra mediu 61 px nas larguras 1920,1440,768 e 360. Na observação de 1440 os sliders e rolagem foram recolhidos; em 768 os seletores ficaram compactos; em 360 Tamanho e Imprimir também estavam no painel. São exemplos medidos, não breakpoints fixos. Os testes verificam também 1024/1280 e o retorno a 1920, sem rolagem horizontal.

## Controles e estados

Temas usam círculos de 20 px em alvos 44 px. Automático usa círculo dividido. Seleção tem contorno e aria-pressed, sem depender somente da cor. A expansão apresenta nomes e marca a opção atual.

Cada Aa usa sua família real e mostra o nome ao passar o mouse ou receber foco. No formato recolhido há lista nomeada. Alinhamento oferece esquerda, centro, direita e justificado por SVGs locais, também com listas nomeadas. Tamanho 20 fica junto do rótulo; A−/A+ não têm borda. Os ícones de play/pausa, imprimir e fechar têm nomes acessíveis e dicas. O painel já mostra nomes, evitando dicas sobrepostas aos seus campos.

Largura usa exclusivamente 30–100%, inclusive no valor anunciado. Novos perfis iniciam em 100%; preferências antigas em pixels são convertidas proporcionalmente à área útil, preservando fonte e alinhamento. O valor relativo acompanha o espaço reservado ao índice.

## Teclado, foco e toque

Botões nativos respondem a Enter/Espaço. Setas navegam entre botões da barra; sliders preservam suas teclas nativas. Menus de escolha usam setas, Home/End e Enter/Espaço; Escape devolve o foco ao acionador. Mais opções é um painel de formulário, não um menu ARIA com sliders indevidos. Escape fecha primeiro popovers, depois índice e finalmente leitor. Ao recolher um controle que estava com foco, o foco passa para Mais opções. Os botões movidos ao painel voltam à sequência Tab; a navegação por setas da linha não os exclui do formulário. Alvos permanecem 44 px e o foco visível é preservado.

As decisões usam como referência a [Toolbar Pattern do W 3C](https://www.w 3.org/WAI/ARIA/apg/patterns/toolbar/), o [exemplo de toolbar](https://www.w 3.org/WAI/ARIA/apg/patterns/toolbar/examples/toolbar/) e [Menu Button Pattern](https://www.w 3.org/WAI/ARIA/apg/patterns/menu-button/). Não se declara auditoria completa de acessibilidade.

## Impressão e limites

Imprimir abre o diálogo nativo. Durante a impressão, a página original é ocultada e somente o artigo é formatado; barra e índice não saem no papel. O estilo original é restaurado após imprimir, cancelar ou fechar o leitor. A extensão não envia o documento: a saída depende do destino escolhido no navegador.

A alteração dos testes de aceite foi autorizada pelo dono: “pode arrumar os testes para as novas situações”. A adaptação preserva os nove critérios funcionais e acrescenta interações de menu. O aceite visual do novo pacote e a primeira publicação continuam pendentes.

![Barra completa no Edge](assets/toolbar-1920.png)
![Barra com redução em 1440 px](assets/toolbar-1440.png)
![Barra compacta em 360 px](assets/toolbar-360.png)
![Painel geral em 360 px](assets/toolbar-menu-360.png)
