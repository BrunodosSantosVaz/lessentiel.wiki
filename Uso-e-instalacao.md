# Uso e instalação

## Estado atual

A extensão Leitor Limpo atende páginas web e arquivos PDF locais em navegadores baseados em Chromium. A extração e as preferências ficam no dispositivo. O MVP não usa conta, backend ou envio de conteúdo.

## Pacote de teste

O pacote universal de teste é gerado no projeto com `npm run package:test`. Extraia o ZIP em uma pasta local. No Chrome, Edge ou Brave, abra a página de extensões, ative o modo de desenvolvedor e escolha **Carregar sem compactação**, apontando para a pasta `chrome-mv3` extraída.

## Páginas web

Use o botão da extensão, o atalho `Alt+Shift+R` ou o menu de contexto para abrir o artigo. A extensão pede acesso à página ativa quando necessário. Para ativação automática, abra **Preferências**, informe um endereço como `https://exemplo.com/*` e conceda a permissão específica apresentada pelo navegador. Remova o site nas mesmas preferências para revogar o acesso.

## PDFs locais

Abra **PDF local** no menu da extensão e selecione um arquivo de até 100 MB. O texto selecionável é extraído no dispositivo. PDFs digitalizados sem camada de texto são identificados; o MVP não inclui OCR.

## Idioma e privacidade

Selecione português do Brasil, inglês ou espanhol em **Preferências** e salve. O idioma, os sites autorizados e os controles de leitura ficam em `chrome.storage.local` no navegador. O pacote não acessa rede para processar páginas ou arquivos.
