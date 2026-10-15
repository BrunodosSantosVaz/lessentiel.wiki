# Uso e instalação

## Estado atual

A extensão Leitor Limpo atende páginas web e arquivos PDF locais em navegadores baseados em Chromium. A extração e as preferências ficam no dispositivo. O MVP não usa conta, backend ou envio de conteúdo.

## Pacote de teste

O pacote universal de teste é gerado no projeto com `npm run package:test`, após `npm ci`. O arquivo sai em `.output/leitor-limpo-0.1.0-chrome.zip`, com o leitor habilitado e sem as permissões sintéticas do build de testes. Extraia o ZIP em uma pasta local. No Chrome (`chrome://extensions`), Edge (`edge://extensions`) ou Brave (`brave://extensions`), ative o modo de desenvolvedor e escolha **Carregar sem compactação**, apontando para a pasta que contém `manifest.json` diretamente. O ZIP tem o manifesto na raiz; não é necessário existir uma subpasta `chrome-mv3`.

O perfil normal (`npm run package`) mantém o leitor desligado enquanto aguarda homologação. Não confunda esse ZIP com o experimental nem distribua a pasta de build gerada pela suíte automatizada, que usa permissões adicionais de teste. A primeira release ainda está em preparação; consulte [[CHANGELOG]] e [[Aceite-do-MVP]].

## Páginas web

Use o botão da extensão, o atalho `Alt+Shift+R` ou o menu de contexto para abrir o artigo. A extensão pede acesso à página ativa quando necessário. Para ativação automática, abra **Preferências**, informe um endereço como `https://exemplo.com/*` e conceda a permissão específica apresentada pelo navegador. Remova o site nas mesmas preferências para revogar o acesso.

## PDFs locais

Abra **PDF local** no menu da extensão e selecione um arquivo de até 100 MiB e 1.000 páginas. O texto selecionável é extraído no dispositivo. PDFs digitalizados sem camada de texto são identificados; o MVP não inclui OCR. A extração é textual e não reproduz o layout, imagens ou diagramação original do PDF.

## Idioma e privacidade

Selecione português do Brasil, inglês ou espanhol em **Preferências** e salve. O idioma, os sites autorizados e os controles de leitura ficam em `chrome.storage.local` no navegador. O pacote não acessa rede para processar páginas ou arquivos.

## Controles e encerramento

No leitor, use os botões de tema, os seletores de fonte/alinhamento e os ajustes de tamanho (14–32 px), largura e entrelinha. O botão **Índice** mostra os títulos; tempo estimado e progresso acompanham a posição. Inicie ou pause a rolagem explicitamente e ajuste sua velocidade. Movimento reduzido do sistema impede iniciar a rolagem automática. **Fechar** ou `Escape` fecha o painel e devolve o foco à página.

## Quando não abrir

Páginas internas do navegador e páginas sem artigo legível podem não aceitar a extensão. Abra um artigo HTTP/HTTPS comum e confira se o pacote experimental foi instalado. Se o atalho estiver ocupado, confira os atalhos das extensões no navegador. Para um PDF inválido ou sem texto, escolha outro arquivo; não há OCR, seleção manual de área nem garantia de leitura de todo documento. Ao atualizar o pacote, recarregue a extensão e a aba de teste.

Edge e Brave são os alvos prioritários, mas a execução automatizada atual foi feita em Chromium Playwright. A confirmação nativa de permissão por site deve ser testada no navegador real; consulte os [[limites da evidência|Aceite-do-MVP]].
