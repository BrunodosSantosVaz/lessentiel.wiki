# Leitura local, tipografia e acabamento — #36

## Problemas reproduzidos

O pacote anterior mantinha Mais opções visível mesmo com espaço, pois metadados eram sempre movidos ao painel. As fontes eram declaradas com @font-face dentro do Shadow DOM; o nome computado mudava, mas os glifos podiam continuar no fallback. A ativação manual filtrava apenas HTTP/HTTPS. O leitor usava um contêiner com rolagem próprio, enquanto a página original continuava ocupando o documento.

Sete novos cenários falharam antes da implementação, no commit de testes 8d2d72a. Dois cenários adicionais verificam desligar a automação local e recusar uma fonte de PDF remota sem requisitá-la.

## Comportamento atual

A barra mede a apresentação completa com Mais oculto. Só recolhe controles se o conjunto exceder o espaço real; Mais desaparece novamente quando a janela aumenta. Tempo de leitura e tempo restante ficam acima do artigo. No Edge Windows observado: 1920 px mantém todos os grupos normais e nenhum Mais; em 1440/1280, ajustes que não cabem vão ao painel; em 768/360, seletores também se compactam. A altura permaneceu 61 px. Esses valores são observações, não breakpoints fixos.

Georgia é do sistema. Literata, Atkinson Hyperlegible Next e Lexend continuam sendo três famílias diferentes, adequadas às opções serifada e sem serifa previstas no produto. Os arquivos WOFF2 empacotados agora são lidos como binários, registrados via FontFace e document.fonts e usados pelo artigo e pelas prévias Aa. Prefixo MLA evita colisão com fontes da página; os FontFaces são removidos ao fechar. O teste usa CSS.getPlatformFontsForNode no Chromium e a conferência nativa do Edge confirmou as mesmas três famílias; essa consulta confere glifos realmente renderizados, não apenas o valor de font-family.

Seleção usa sombra rente, sem o anel afastado da amostra. O foco por teclado mantém indicação independente. Sépia passa a #FAF7F0, com texto #342D22; Escuro passa a #292A2D, com texto #D4D4D4. Automático resolve os temas branco/escuro atualizados. A escolha é inspirada na suavidade solicitada pelo dono; não se declara reprodução exata dos temas proprietários do Edge.

O leitor usa a rolagem vertical nativa do navegador. A página original fica temporariamente oculta e inerte, e suas propriedades inline, atributos e posição de rolagem são restaurados ao fechar. Índice e painel de ajustes podem rolar internamente quando seu conteúdo exceder a altura, sem criar uma segunda rolagem para o artigo. Impressão permanece só do artigo.

## HTML e PDF locais

O pacote experimental declara acesso somente a file://, além do activeTab e das permissões opcionais específicas de sites existentes. O Edge controla separadamente “Permitir acesso a URLs de arquivo”; a extensão consulta esse estado e oferece um atalho aos detalhes, sem mudar a configuração do perfil do usuário.

Com acesso concedido e “Abrir arquivos locais automaticamente” ligado, abrir um HTML local ativa o extrator. Abrir um arquivo com caminho terminado em .pdf, sem diferenciar maiúsculas, leva a aba ao leitor PDF da própria extensão. Os bytes são lidos neste dispositivo; há limite de 100 MB durante o streaming e 1000 páginas no parser. PDF sem texto explica que precisa de OCR. Fechar retorna ao original; uma marca transitória por aba evita redirecionamento em ciclo e é consumida na volta ou eliminada quando a aba fecha.

Desligar a automação preserva ativação manual. A página de importação PDF continua disponível como fallback interno, sem entrada no popup ou nas preferências. PDFs web não são baixados automaticamente por este fluxo: source aceita somente file:// com extensão .pdf e acesso local liberado. Links sem sufixo .pdf e PDFs digitalizados não ganham detecção de MIME/OCR nesta revisão.

O popup concentra a ação de leitura e o acesso a Preferências. As preferências organizam idioma, documentos locais e sites automáticos em cartões, com estados de acesso, vazio e confirmação. Sites aceitam uma URL comum e exibem a origem; a permissão continua sendo solicitada somente para aquela origem e pode ser revogada.

## Evidência e limites

Os dois documentos privados indicados pelo dono foram conferidos no Edge 155 em perfil isolado. HTML e PDF abriram no leitor; o PDF voltou ao original. Nenhum conteúdo, screenshot ou cópia desses documentos foi incluído no repositório, na Wiki ou no pacote. As capturas abaixo usam texto fictício.

A homologação visual do dono e a primeira release continuam pendentes. Os critérios originais CA-01 a CA-09 continuam em vigor, com seletores, cores e alvo de rolagem adaptados à interface solicitada e à autorização do dono para atualizar os testes.

![Barra normal no Edge](assets/refined-1920.png)
![Sépia suave](assets/refined-sepia.png)
![Escuro suave](assets/refined-dark.png)
![Preferências](assets/refined-preferences.png)
![Preferências em 360 px](assets/refined-preferences-360.png)
![Popup](assets/refined-popup.png)

## Referências técnicas

- [Font Loading API — MDN](https://developer.mozilla.org/en-US/docs/Web/API/CSS_Font_Loading_API)
- [FontFaceSet.add — MDN](https://developer.mozilla.org/en-US/docs/Web/API/FontFaceSet/add)
- [Acesso local controlado pelo navegador — Chrome Extensions](https://developer.chrome.com/docs/extensions/reference/extension#method-isAllowedFileSchemeAccess)
- [Padrões de URL e file:// — Chrome Extensions](https://developer.chrome.com/docs/extensions/develop/concepts/match-patterns)

## Revisão #47 — PDF manual
A descrição de ativação automática de PDF acima registra a entrega #36 e foi substituída pela [[RN-0006-PDF-manual]]. Agora somente HTML local pode abrir automaticamente. PDF permanece nativo até ação explícita; o retorno não precisa mais de marca em storage.session. O texto PDF ganha recomposição por coordenadas. Veja [[Uso-e-instalacao]] e [[docs-decisoes-ADR-0008-pdf-manual]].
