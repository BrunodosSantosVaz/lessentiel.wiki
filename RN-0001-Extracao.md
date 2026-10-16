situacao: vigente

# RN-0001 — Extração segura de páginas

Dado artigo legível numa aba Chromium, quando a pessoa acionar a extensão, então o conteúdo principal aparece em coluna única e mantém estrutura semântica útil. A extensão remove decoração e não executa marcação ou URLs fornecidas pela página. Ao fechar o leitor, a página original volta ao estado acessível anterior.

### Complemento #38 — semântica e imagens
Preservar blockquote, q, cite, listas, definições, figuras/legendas, tabelas/caption, código e ênfases sanitizadas; não copiar estilos ou scripts da origem. Imagens editoriais ficam sem src no artigo inicial e só recebem uma URL validada após a preferência Exibir imagens ser ativada. Remover anúncios com marcações reconhecidas, fontes publicitárias conhecidas, pixels de rastreio e URLs inseguras. Não enviar texto ao habilitar imagens. O carregamento opcional consulta os servidores das imagens; não representa processamento remoto do documento.

### Correção #47 — contêineres de artigo
O artigo final preserva todo o conteúdo sanitizado retornado pelo Readability, inclusive parágrafos irmãos de um article de cabeçalho vazio. Contêineres article internos são desembrulhados porque o painel cria seu próprio artigo. O teste #47 de `tests/regression/reader.spec.ts` verifica primeiro/último parágrafos, ausência de artigo aninhado e restauração. A URL exata do G1 relatada pelo dono não pôde ser acessada nesta sessão; a reprodução usa HTML fictício estruturalmente equivalente, sem copiar a matéria.
