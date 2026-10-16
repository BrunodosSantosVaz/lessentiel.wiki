# Leitura editorial e controles — #38

## Problemas e decisão
O dono relatou setas redundantes, fonte fora do padrão fornecido, índice plano, ausência de imagens, citações pouco distinguíveis e popup cortado. Pediu preservação de HTML semântico em uma coluna, com ritmo de jornal.

## Interação
Desktop: escolher diretamente temas, famílias e alinhamentos. Compacto: botão da opção atual e seta abrem a lista para baixo. Fonte: − Aa 100% +, 100%=20px, limites 14–32px. Índice: listas aninhadas por H1–H6, com foco e navegação preservados. Imagens: botão com estado anuncia a preferência; inicia desligado, não carrega arquivos ocultos e não altera o texto. Citações usam borda lateral, itálico e espaçamento; tabelas/código podem rolar internamente em telas estreitas, sem criar segunda coluna.

## Análise de UI/UX do popup
A largura limitada por 100vw no body depende do viewport durante o dimensionamento automático do popup e pode recortar ações. A proposta define a largura na raiz da janela, mantém conteúdo com box-sizing e botões integrais e reduz espaços sem perder alvos de 44px. Mensagens têm espaço próprio, quebram linha e preservam a ação de tentar novamente. O teste deve abrir o popup pela API nativa da extensão, além de verificar páginas em abas.

## Evidência e rastreabilidade
RN-0001/0002/0004/0005. Testes: tests/regression/editorial-controls.spec.ts (#38); aceites existentes preservados. Primeiro commit somente testes: c6b6ae0. A execução local foi bloqueada antes do Chromium iniciar por setsockopt não permitido. A CI38847353256 reproduziu cinco falhas funcionais; a instrumentação inicial do popup foi corrigida para CDP. O job check116804651015 da CI38848619081, SHA29f9030, aprovou 9 aceites e 36 regressões, incluindo os seis cenários #38, além da ordem de regressão e documentação. Verificação nativa do popup inclui largura, altura e geometria integral de ambas as ações.

## Limitações
A filtragem de anúncios usa marcas reconhecidas e fontes publicitárias conhecidas; páginas que misturam anúncios sem identificação podem exigir ajuste futuro. Imagens do PDF não são extraídas. Imagens externas exigem rede quando o leitor opta por exibi-las. A homologação no navegador do dono permanece pendente.

## Adaptação autorizada do CA-06
O aceite antigo exigia a seta de tema no PDF desktop, incompatível com a remoção explícita solicitada. A autorização persistente do dono até a primeira release foi registrada por bb decision approved:test-change em #38 e no PR#39, citando “pronto feito, pode continuar rodar o que tem que rodar, com tudo autorizado até a saida do primeiro relese”. Apenas a asserção da seta foi substituída por escolher Sépia usando opções diretas ou menu responsivo e verificar o tema aplicado. Foram preservados os nove cenários e os limites/leitura do PDF; o teste passou na CI.
