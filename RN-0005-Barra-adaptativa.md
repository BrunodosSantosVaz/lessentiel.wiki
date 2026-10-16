situacao: vigente

# RN-0005 — Barra adaptativa e impressão do artigo

Dado o leitor aberto, os controles ocupam uma linha. Quando falta espaço, controles visuais se tornam seletores compactos e ajustes são movidos para um painel com nomes. Nenhuma ação pode desaparecer sem alternativa acessível. Índice aparece primeiro e Fechar continua acessível.

Temas usam amostras com identificação acessível; fontes usam prévias Aa; alinhamento oferece esquerda, centro, direita e justificado. Tamanho mostra o valor junto do rótulo. Largura exibe somente porcentagem e persiste, com migração de preferências antigas. Menus operam por teclado, preservam foco e cabem na janela.

Imprimir abre o diálogo do navegador com o artigo, sem página original, barra ou índice. A apresentação anterior é restaurada ao terminar ou fechar o leitor. Complementa RN-0002, sem substituí-la.

Evidência: oito cenários #34 de tests/regression/responsive-toolbar.spec.ts; critérios CA-01 a CA-09 preservados e adaptados à nova interação com autorização do dono.

Complemento #36: medir o conjunto normal antes de recolher; sem controles no overflow, Mais fica oculto. Tempo estimado e restante aparecem acima do artigo. Ao expandir com foco em Mais e ocultá-lo, devolver foco a Índice.

Complemento #38: a seta não existe visualmente junto das opções diretas; aparece apenas no grupo compactado. Menus abrem para baixo e limitam sua altura ao espaço livre. O controle de tamanho foi substituído por − Aa 100% +, mantendo limites e atalhos anteriores. Exibir imagens segue a mesma regra de overflow com acesso por teclado.
