# ADR-0004 — Barra em linha única com redução progressiva

Estado: aceito para implementar o pedido explícito do dono; homologação visual pendente.

## Contexto
O dono pediu amostras de tema, fontes Aa, alinhamento por ícones, largura apenas percentual, ícones play/imprimir/fechar e uma única linha. Os testes antigos representavam seletores e campos sempre visíveis; o dono autorizou adaptá-los nesta conversa.

## Decisão
Separar apresentação/adaptação da toolbar do ciclo de leitura em reader-toolbar.ts, sem biblioteca nova. Medir larguras com ResizeObserver e recolher grupos antes de haver quebra de linha, preservando o estado em um conjunto de controles. Listas nomeadas e dicas mantêm descoberta e acessibilidade. Usar SVGs locais, largura percentual canônica e migração das preferências anteriores. Imprimir somente o artigo pelo diálogo nativo e restaurar a página.

## Alternativas e consequências
Encolher alvos ou adicionar scroll horizontal sacrificaria uso por toque. Breakpoints fixos não considerariam idioma, fonte e largura real. Duplicar a interface exigiria sincronização adicional. A redução progressiva aumenta o código de apresentação e exige testes de resize, foco e migração. O painel não altera a altura da linha. Fontes offline, sanitização e permissões permanecem iguais.

## Evidência e entrega
Os cinco cenários iniciais foram escritos antes da implementação (8031125) e falharam. Dois casos adicionais cobrem migração e foco ao redimensionar. Um oitavo caso demonstrou a falha de Tab após mover botões ao painel e confirmou a restauração da sequência de teclado. Os critérios de aceite continuam nove, com interações adaptadas sob autorização do dono; não há marca de pendência removida para contornar falhas. Wiki e pacote são experimentais até reteste; não se declara produção.
