situacao: vigente

# RN-0006 — Ativação manual e recomposição de PDF

## Decisão
A pedido explícito do dono na #47, esta regra substitui a ativação automática de PDF descrita no complemento #36 da RN-0003. A abertura automática de HTML local continua opcional. As demais regras de PDF e preferências da [[RN-0003-PDF-e-preferencias]] permanecem válidas.

## Comportamento
Abrir ou recarregar um PDF local deixa o visualizador nativo do navegador aberto. Com acesso a URLs de arquivo concedido, a pessoa usa a ação de leitura no popup, o ícone sem popup, o atalho Alt+Shift+R ou o menu de contexto para ativar o leitor. Repetir a ação manual na página própria do PDF, Fechar ou Voltar ao PDF original devolve a aba ao arquivo, sem reativação automática. O nome da preferência é Abrir HTML local automaticamente.

A extração agrupa fragmentos por posição em linhas e parágrafos. Detecta duas colunas de texto com separação clara, lê a coluna esquerda antes da direita e apresenta o resultado em uma coluna. Títulos que atravessam as colunas separam seções. A recomposição é heurística: tabelas, diagramações irregulares, texto vertical e PDFs sem estrutura podem exigir o visualizador original. Não há OCR, novas permissões ou dependências. O fluxo continua limitado a arquivos locais de até 100 MB/1.000 páginas.

## Evidência
O teste de comportamento #47 RN-0006 em `tests/regression/polished-reader.spec.ts` verifica abrir/recarregar nativamente, ativar, desativar, reativar e fechar. Os testes #47 RN-0003 desse arquivo e de `tests/regression/pdf-text.spec.ts` verificam um PDF sintético com duas colunas, palavras fragmentadas, hifens e parágrafos. CA-06 mantém texto/limites/arquivo digitalizado; o teste de fonte remota rejeitada continua válido. [[docs-decisoes-ADR-0008-pdf-manual]].

O aceite dedicado `tests/aceite/47-pdf-manual/reader.spec.ts:CA-10` verifica a RN-0006 sem alterar os nove aceites existentes.

A ordenação também cobre colunas com linhas em alturas diferentes, sem exigir baselines coincidentes. A regressão de ativação rejeita retorno para outro PDF local, URL HTTPS ou mensagem de outra página da extensão.
