# Uso e instalação

## Estado atual

A extensão L’Essentiel atende páginas web e arquivos PDF locais em navegadores baseados em Chromium. A extração e as preferências ficam no dispositivo. O MVP não usa conta, backend ou envio de conteúdo.

## Instalação pela Chrome Web Store

A forma recomendada de instalar é pela [página do L’Essentiel na Chrome Web Store](https://chromewebstore.google.com/detail/l%E2%80%99essentiel/fcenhpjbliogldghnalpcnibefemhdof). Escolha **Usar no Chrome** (ou **Adicionar ao Chrome**) e confirme as permissões. Navegadores Chromium, como Edge e Brave, também aceitam extensões da loja. A loja atualiza a extensão automaticamente. Para ler PDFs locais, ative o acesso a URLs de arquivo nos detalhes da extensão.

## Pacote de teste

O pacote universal experimental é gerado no projeto com `npm run package:test`, após `npm ci`. Ele habilita o leitor sem as permissões sintéticas do modo de testes. Extraia o ZIP em uma pasta local. No Edge (`edge://extensions`), Chrome (`chrome://extensions`) ou Brave (`brave://extensions`), ative o modo de desenvolvedor e escolha **Carregar sem compactação**, apontando para a pasta que contém `manifest.json` diretamente. O ZIP tem o manifesto na raiz; a pasta não precisa se chamar `chrome-mv3`.

O perfil normal (`npm run package`) mantém o leitor desligado enquanto aguarda homologação. O build usado pela suíte de testes não deve ser distribuído. Para atualizar uma revisão experimental sem perder preferências, substitua os arquivos na mesma pasta da extensão, use Recarregar na página de extensões e recarregue o artigo. Não remova a instalação anterior para atualizar; consulte o procedimento da candidata ao final desta página.

## Páginas web

Use o botão da extensão, o atalho `Alt+Shift+R` ou o menu de contexto para abrir o artigo. A extensão pede acesso à página ativa quando necessário. Para ativação automática, abra **Preferências**, informe um endereço como `https://exemplo.com` e conceda a permissão específica apresentada pelo navegador. Remova o site nas mesmas preferências para revogar o acesso.

O extrator inclui texto já carregado em Shadow DOM aberto, como o componente de artigo observado no MSN. Componentes fechados, conteúdo ainda não carregado e páginas internas do navegador podem não ser lidos. Fragmentos compostos apenas de pontuação ou controles não são exibidos como artigo. Se necessário, aguarde a página carregar e tente novamente. O texto permanece local; a extensão não consulta APIs para buscar a matéria por fora da página.

Na barra, escolha o tema, a fonte e os ajustes de leitura; o tema cobre a tela toda. O controle **− Aa 100% +** ajusta de 70% a 160% (14–32 px, sendo 100%=20 px). **Índice** abre uma coluna à esquerda do artigo; em telas estreitas abre um painel lateral recolhível. **Recolher navegação** ou Escape fecha esse painel; **Iniciar rolagem** e a velocidade controlam o movimento automático. **Fechar**, `Escape` ou a ativação manual novamente fecham o leitor, restaurando a página.

Escolha **Auto** para acompanhar o tema claro/escuro do sistema. A preferência permanece automática ao reabrir o leitor e muda junto com o sistema enquanto ele estiver aberto. Para manter uma aparência fixa, escolha Branco, Sépia, Escuro ou Preto; nesse caso, mudanças do sistema não alteram a sua escolha.

Use **Alinhamento do texto → Centralizado** para centralizar o texto. Para ocupar toda a largura útil do monitor, leve **Largura do texto** até o último passo, identificado como **100%**. Não há teto de 1.000 px nesse modo. Margens de leitura e o índice aberto reservam seu espaço. O padrão usa Georgia, e as três fontes incluídas continuam no seletor. Alinhamento e largura são salvos neste navegador.

## PDFs locais

Abra o PDF local normalmente: o visualizador do navegador permanece aberto, inclusive ao recarregar a aba. Para ativar o L’Essentiel, permita acesso a URLs de arquivo nos detalhes da extensão e use a ação de leitura no popup ou Alt+Shift+R. Acione novamente, use Fechar ou Voltar ao PDF original para retornar ao arquivo. A preferência **Abrir HTML local automaticamente** não ativa PDFs.

O texto selecionável é recomposto em linhas e parágrafos, com ordenação de duas colunas quando há separação clara, e aparece em uma coluna no leitor. Arquivos complexos podem precisar do visualizador original. Limites: 100 MiB e 1.000 páginas. PDFs digitalizados sem texto precisam de OCR, que não faz parte do MVP. Esse fluxo atende arquivos locais com caminho terminado em .pdf; links PDF da internet não são importados. [[RN-0006-PDF-manual]].

## Idioma e privacidade

Selecione português do Brasil, inglês ou espanhol em **Preferências** e salve. O idioma, os sites autorizados e os controles de leitura ficam em `chrome.storage.local` no navegador. O pacote não acessa rede para processar páginas ou arquivos.

## Barra no pacote experimental

Capturas feitas no Edge do Windows, em perfil isolado e com texto fictício. Não contêm a referência privada fornecida pelo dono.

![Tema claro](assets/refined-1920.png)

![Tema escuro](assets/refined-dark.png)

![Leitor em 360 px](assets/refined-360.png)


## Barra em uma linha — #34

Índice é o primeiro ícone. Escolha um círculo para mudar de tema; a seta só aparece quando o grupo está compactado e abre a lista com nomes abaixo da barra. Cada Aa aplica a fonte que representa; mouse e foco mostram seu nome. Use os ícones de alinhamento ou a respectiva lista. Tamanho usa o controle segmentado − Aa porcentagem +.

Largura usa apenas porcentagem. O botão de três pontos abre Mais opções: nele ficam os controles que não couberam, incluindo largura, entrelinha e rolagem/velocidade quando recolhidos. Ao ampliar a janela eles voltam automaticamente à linha quando há espaço. Imprimir pode estar na linha ou nesse painel; Fechar permanece no final. No formato compacto, os seletores abrem listas nomeadas.

Escape recolhe a lista/painel antes de fechar o índice ou o leitor. Enter e Espaço acionam botões; sliders mantêm suas teclas nativas. Imprimir usa o diálogo do navegador e prepara somente o artigo. Consulte [[Barra-adaptativa-UI-UX]].

## Documentos locais e menu atualizado — #36
No Edge, abra edge://extensions, entre nos detalhes do L’Essentiel e ative **Permitir acesso a URLs de arquivo**. Em Preferências, **Abrir HTML local automaticamente** controla somente HTML local. Reabra/recarregue o HTML para ativação automática. PDF abre no visualizador nativo e exige ação manual; veja a seção PDFs locais. A #47 substitui a ativação automática de PDF da #36. Se desligar a automação, use o botão de leitura ou o atalho Alt+Shift+R na aba do arquivo. O popup agora oferece leitura e Preferências, sem Abrir PDF. O controle local e o estado de acesso ficam no cartão Documentos locais. PDFs digitalizados precisam de OCR; não há OCR neste produto.

## Leitura editorial e imagens — #38
O índice diferencia títulos e subtítulos. Citações têm marcação própria; listas, tabelas e código preservam a estrutura em uma coluna. O botão **Exibir imagens** alterna entre ativado/desativado; pode estar em Mais opções numa janela estreita. Imagens começam desligadas e a preferência é salva no dispositivo. Anúncios identificáveis são removidos; ao ativar, as imagens editoriais são requisitadas aos servidores de origem, sem envio do texto e sem Referer. PDFs continuam oferecendo somente o texto extraído.

## L’Essentiel — candidatas de homologação
O produto passa a se chamar L’Essentiel. Em Preferências → Sobre, consulte versão, licença e links de documentação/suporte. A nova candidata é identificada como 0.1.0-rc.2 (confira a disponibilidade em Releases); para a primeira instalação, extraia seu ZIP numa pasta e carregue-a no modo de desenvolvedor. Para atualizar preservando preferências, feche o navegador, substitua os arquivos na mesma pasta da instalação anterior e use Recarregar em chrome://extensions ou edge://extensions; confira nome e versão em Sobre. Remover a extensão e carregar outra pasta cria uma instalação nova e apaga os dados locais da anterior; faça isso somente se quiser começar do zero. O acesso a arquivos precisa do opt-in nativo do navegador. As preferências são conservadas ao atualizar a mesma instalação; remover a extensão apaga seus dados locais conforme o navegador. A prévia ainda depende de homologação do dono e não representa publicação estável em loja.
