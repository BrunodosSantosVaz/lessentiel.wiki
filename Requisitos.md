# Requisitos e regras de negócio

Os critérios do MVP vêm do plano aprovado e da entrevista F1. Cada regra é ligada a um teste de aceite antes de sua tarefa implementadora.

## RF-0001 — Protótipo visual

O protótipo F3 demonstra localmente os fluxos de leitura. Ele não representa implementação funcional da extensão.

## RF-0002 — Extração local de páginas

A extensão Chromium lê uma página sob ação explícita, apresenta o artigo principal numa camada isolada e higienizada e mantém o conteúdo no dispositivo.

## RN-0001 — Extração segura de páginas

situacao: vigente

Dado um artigo legível numa aba Chromium, quando a pessoa acionar a extensão, então o conteúdo principal aparece em coluna única e mantém a estrutura semântica útil. A extensão remove decoração e não executa marcação ou URLs fornecidas pela página. O leitor mantém a página original intacta ao fechar.

## RN-0002 — Controles de leitura acessíveis

situacao: planejada

Dado o leitor aberto, quando tema, fonte, tamanho, largura, entrelinha ou alinhamento forem alterados, então a configuração deve atualizar a leitura, respeitar limites e preservar a posição aproximada. O índice navega por título, o tempo usa apenas o texto extraído e a rolagem automática pode iniciar, pausar e ajustar velocidade.

## RN-0003 — PDF e preferências locais

situacao: planejada

Dado um PDF local com camada de texto, quando for aberto pelo seletor, então o PDF.js deve extrair o texto neste dispositivo. Arquivos sem texto selecionável recebem mensagem clara. Preferências e sites automáticos ficam exclusivamente em `chrome.storage.local`; permissões de sites são opcionais e específicas.

## RN-0004 — Idiomas e pacote local

situacao: planejada

Dado o navegador em pt-BR, en ou es, quando a interface abrir, então os rótulos devem estar traduzidos. O ZIP universal deve instalar-se manualmente em Chromium e funcionar sem conta, backend ou transmissão de conteúdo.

## RN-0099 — Protótipo navegável aprovado

situacao: planejada

O protótipo F3 apresenta os fluxos principais da experiência. Ele é uma referência de interação e design, não uma implementação das funções do MVP.
