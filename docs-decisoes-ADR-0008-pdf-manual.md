# ADR-0008 — PDF nativo primeiro e leitura manual

Estado: aceito para implementar o pedido do dono; homologação humana pendente.

## Contexto
O dono relatou que PDFs eram abertos diretamente pelo leitor e que o texto ficava desalinhado. Pediu: “quero abrir o pdf normal nop navegador e ativae ele igual faço nas paginas a=html poder ativar e desativar”. Autorizou as correções e uma nova release de homologação. Esta decisão substitui a parte de ativação automática de PDF e do bypass transitório do ADR-0005.

## Decisão
Ignorar arquivos PDF na ativação automática de documentos locais. Preservar o visualizador nativo até uma ação explícita e reconhecer a página própria do PDF para alternar de volta ao arquivo. Validar protocolo/host/caminho da página da extensão e source file:// terminado em .pdf. O retorno por mensagem só aceita o source da própria página remetente. A preferência de automação passa a mencionar somente HTML; a chave de armazenamento permanece compatível.

Usar coordenadas do PDF.js já instalado para recompor linhas, espaços, parágrafos e duas colunas claras, sem copiar posicionamento absoluto para o leitor. Manter uma coluna, texto inserido com textContent, processamento local, limites e opt-in do navegador.

## Alternativas e consequências
Injetar no visualizador PDF interno não é suportado. Conservar o redirecionamento automático contrariaria o pedido. Adicionar serviço remoto, OCR ou uma nova biblioteca de layout ampliaria escopo e dependências sem necessidade. A recomposição é heurística; arquivos com diagramação complexa podem precisar do original. PDFs de links da internet continuam fora deste fluxo: o escopo aprovado é local e a pergunta de esclarecimento ainda não recebeu resposta. Não há mudança de modelo de dados, backend, C4, stack ou identidade visual.

## Validação
Primeiro commit 031154c contém somente testes. CI 38856759795: nove aceites passaram e três regressões reproduziram corpo de artigo perdido, redirecionamento automático e PDF inteiro em um parágrafo. Implementação f350118 e cenários adicionais estão sujeitos à CI final e revisão independente do PR #48. [[RN-0006-PDF-manual]].

Na revisão, o helper foi dividido pelas etapas de recomposição (COD-09). Foi acrescido teste de colunas com linhas em alturas diferentes e de rejeição de retorno fora do arquivo/página autorizados. Não ampliar tolerâncias de tempo ou desligar checks.
