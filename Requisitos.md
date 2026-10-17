# Requisitos e regras de negócio

Os critérios do MVP vêm do plano aprovado e da entrevista F1. Cada regra é ligada a um teste de aceite antes de sua tarefa implementadora.

## RF-0001 — Protótipo visual

O protótipo F3 demonstra localmente os fluxos de leitura. Ele não representa implementação funcional da extensão.

## RF-0002 — Leitura local

A extensão Chromium lê páginas web por ação explícita e arquivos PDF escolhidos localmente, apresenta conteúdo higienizado num leitor acessível e mantém conteúdo, permissões opcionais, idioma e preferências no dispositivo. Não usa conta, backend nem transmite o texto lido.

## RN-0001 — Extração segura de páginas

situacao: vigente

Dado um artigo legível numa aba Chromium, quando a pessoa acionar a extensão, então o conteúdo principal aparece em coluna única e mantém a estrutura semântica útil. A extensão remove decoração e não executa marcação ou URLs fornecidas pela página. O leitor mantém a página original intacta ao fechar.

## RN-0002 — Controles de leitura acessíveis

situacao: vigente

Dado o leitor aberto, quando tema, família e tamanho da fonte, largura, entrelinha ou alinhamento forem alterados, então a leitura atualiza sem deslocar deliberadamente o texto e a preferência fica apenas no armazenamento local da extensão. O tamanho da fonte permanece entre 14 e 32 px. O índice navega por títulos e mostra o progresso e o tempo estimado com base no texto. A rolagem automática inicia e pausa explicitamente, permite ajustar a velocidade e não inicia sob movimento reduzido.

## RN-0003 — PDF e preferências locais

situacao: implementada-em-pacote-de-teste

Dado um PDF local com camada de texto, quando for aberto pelo seletor, então o PDF.js extrai o texto neste dispositivo. Arquivos sem texto selecionável recebem mensagem clara. A lista de sites automáticos fica exclusivamente em `chrome.storage.local`; permissões de sites são opcionais, específicas e removíveis.

## RN-0004 — Idiomas e pacote local

situacao: implementada-em-pacote-de-teste

Dado o navegador em pt-BR, en ou es, quando a interface abrir, então os rótulos são traduzidos. O ZIP universal instala-se manualmente em Chromium e funciona sem conta, backend ou transmissão de conteúdo.

## Evidência adicional de RN-0001 e RN-0002

A correção #26 mantém as regras vigentes e amplia a implementação e os testes: `tests/regression/reader.spec.ts` cobre a leitura de componentes abertos, fragmentos vazios, sanitização e restauração (RN-0001), além da barra compacta, estado do tema e layout em 360 px (RN-0002). Os nove cenários de aceite do épico permanecem intactos. Rastreabilidade e limites em [[Correcao-26]].

## RN-0099 — Protótipo navegável aprovado

situacao: planejada

O protótipo F3 apresenta os fluxos principais da experiência. Ele é uma referência de interação e design, não uma implementação das funções do MVP.

A opção Auto de RN-0002 é verificada pelo cenário #30 em tests/regression/reader.spec.ts: sistema claro/escuro, persistência e prioridade da escolha manual.

A #32 complementa a evidência RN-0002 em quatro cenários de `tests/regression/layout.spec.ts`: grupos horizontais, índice lateral, centralização/largura total persistidas e recolhimento do painel por teclado.

## Barra adaptativa — #34

A revisão solicitada pelo dono substitui a quebra da toolbar em várias linhas por uma única linha, com controles visuais e redução progressiva. Temas circulares, Aa com família real, alinhamento por ícones (incluindo direita), Tamanho com valor junto do rótulo, largura exclusivamente percentual e ícones play/imprimir/fechar. Controles recolhidos ficam em listas nomeadas e no painel Mais opções. Veja [[Barra-adaptativa-UI-UX]], [[RN-0005-Barra-adaptativa]] e [[docs-decisoes-ADR-0004-barra-adaptativa]]. Alvos44px, tokens e fundos dos temas preservados; ícones são SVGs locais e estados têm identificação acessível.

## Complemento solicitado na #36
RF-0002 inclui detecção de HTML/PDF locais com consentimento de acesso no navegador e preferência de automação. Conservar limites e processamento local; não baixar source remoto no leitor PDF. Fontes devem ser comprovadas pela renderização real. Exibir More/Mais apenas após medir que a barra completa não cabe; usar rolagem nativa do artigo e restauração ao fechar. [[Leitura-local-e-acabamento]].

## RN-0006 — PDF manual (#47)
A abertura automática de PDF da #36 é substituída por [[RN-0006-PDF-manual]]; HTML local mantém automação opcional. A regra original RN-0003 de processamento, limites e preferências continua vigente. Teste de comportamento #47 RN-0006 em `tests/regression/polished-reader.spec.ts`; recomposição em #47 RN-0003 nos testes de regressão PDF.

O aceite dedicado `tests/aceite/47-pdf-manual/reader.spec.ts:CA-10` verifica a RN-0006 sem alterar os nove aceites existentes.

## RF-0003 — Plano de controle da primeira publicação
Configuração, esteira gerada, contrato de autonomia preservado e checklist local formam a manutenção da main em [[Bootstrap-producao]]. Não equivalem a aplicação publicada.
