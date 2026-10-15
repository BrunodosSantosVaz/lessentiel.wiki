situacao: vigente

# RN-0002 — Controles de leitura acessíveis

Dado o leitor aberto, quando tema, família e tamanho da fonte, largura, entrelinha ou alinhamento forem alterados, então a leitura atualiza sem deslocar deliberadamente o texto e a preferência fica apenas no armazenamento local da extensão. O tamanho da fonte permanece entre 14 e 32 px.

O índice lista os títulos extraídos e navega para a seção escolhida. O tempo de leitura estima 200 palavras por minuto; progresso e tempo restante acompanham a rolagem. A rolagem automática inicia e pausa por controle explícito e permite ajustar a velocidade. Com `prefers-reduced-motion: reduce`, ela não inicia.

Os quatro temas (branco, sépia, escuro e preto) usam as cores aprovadas no DESIGN. O seletor oferece Literata, Atkinson Hyperlegible Next e Lexend com fontes WOFF2 locais e licenças incluídas no pacote. Ao fechar, o foco retorna ao elemento que abriu o leitor. Os controles têm rótulos acessíveis, foco visível, alvos de toque de pelo menos 44 × 44 px e podem ser usados por teclado; o tempo restante chega a zero no fim do artigo. Os critérios CA-03, CA-04 e CA-05 cobrem estilos, persistência, índice, progresso, pausa, velocidade e movimento reduzido.

Complemento #36: FontFaces reais no artigo e nas prévias Aa; Sépia e Escuro suaves; seleção com sombra rente e foco independente. Usar rolagem da janela, preservando estilos, atributos e posição da página original para restaurar ao fechar.
