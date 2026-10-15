# ADR-0005 — Leitura local, fontes reais e uma rolagem

Estado: aceito para implementar o pedido explícito do dono; homologação visual pendente.

## Contexto e decisão
Após reteste, o dono pediu ativação direta de HTML/PDF locais, remoção de Abrir PDF do menu, fontes Aa reais, temas suaves, seleção discreta e fim da rolagem concorrente. Registrar FontFaces binários no documento e removê-los no encerramento. Manter o corpo original oculto e restaurável; o leitor usa o scroll da janela. Medir a toolbar completa antes de recolher controles e esconder Mais sem conteúdo.

Declarar file:// somente nos builds com leitura habilitada, respeitando a opção de acesso do navegador e uma preferência local de automação. PDF local é lido na página da extensão com limites existentes, validação de esquema/sufixo e marca de retorno em storage.session por aba, sem conteúdo persistido. O popup fica com leitura e preferências; a importação manual é fallback interno. Não adicionar permissão global HTTP, backend, dependência ou OCR.

## Consequências e alternativas
Acesso a arquivos depende do opt-in do Edge; não é possível habilitá-lo silenciosamente. Injetar no visualizador interno do navegador não é um caminho suportado: o leitor da extensão trata os bytes locais. Rolagem nativa exige preservar e restaurar estilos/posição, em vez de manter dois contêineres. CSS computado não prova carregamento de fonte: a regressão consulta as fontes que renderizam os glifos. O seletor PDF antigo é mantido para importação manual e aceites de limites, sem entrada no popup.

## Evidência
Sete testes inicialmente vermelhos, mais dois casos de controle de automação e validação de origem. Testes de aceite mantêm nove critérios e permissões por origem; as mudanças autorizadas atualizam cores, rolagem e texto da lista. Documentos privados foram testados somente no dispositivo. Evidências visuais sintéticas em [[Leitura-local-e-acabamento]]. Produção permanece com flag desligada.
