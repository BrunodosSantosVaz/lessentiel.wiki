# Inventário de dados

Inventário técnico do MVP, derivado dos usos de `chrome.storage.local`, da extração web e do seletor de PDF. Não há operador de backend recebendo o conteúdo nem cadastro no produto.

| Dado | Finalidade | Onde e por quanto tempo | Exclusão |
| --- | --- | --- | --- |
| HTML e texto do artigo | Extrair e apresentar a leitura solicitada | Memória da aba, durante sua vida; o painel é removido ao fechar | Fechar leitor e aba; sem gravação em storage pela extensão |
| Arquivo PDF e texto extraído | Ler o documento escolhido | Memória da página PDF/worker, durante sua vida | Fechar a aba PDF; não há upload nem biblioteca persistida de documentos |
| Nome do PDF | Título da leitura | Memória da página PDF | Fechar a aba PDF |
| Preferências de leitura e idioma (`readerPreferences`) | Personalizar a apresentação | `chrome.storage.local`, até alteração ou remoção da extensão | Alterar nas preferências ou desinstalar a extensão |
| Padrões de sites (`automaticSites`) | Ativação nos sites escolhidos | `chrome.storage.local`, até remoção do site ou da extensão | Remover em Preferências; a ação também revoga a permissão correspondente |
| Permissão opcional de origem | Autorizar a injeção automática | Gerida pelo navegador, enquanto concedida | Remover o site em Preferências ou revogar no navegador |

O conteúdo pode incluir dados pessoais ou sensíveis; o projeto adota ASVS L2. O tratamento local acontece por ação da pessoa (abertura de página/PDF ou concessão opcional por site). Não se presume consentimento para transmissão, publicidade, analytics ou sincronização: não existem no MVP. Qualquer coleta futura exige uma decisão específica antes da implementação.

Preferências e domínios podem revelar hábitos de leitura a quem tiver acesso ao perfil do navegador. Proteja o perfil e o dispositivo. Não há exportação ou backup de preferências implementado, nem promessa de limpeza imediata da memória gerenciada pelo navegador. Consulte [[Seguranca-e-privacidade]] e [[Operacao]].

A #32 acrescenta `alignment: center` e `widthMode: full/custom` à preferência local existente. A largura numérica legada é preservada; sem `widthMode`, é tratada como personalizada. O estado aberto/fechado do índice é transitório e não é armazenado.

A #34 usa widthPercent30–100 como largura canônica e inclui alinhamento right. Os campos antigos de largura são lidos para migração; listas abertas e distribuição dos controles são transitórias. Impressão prepara conteúdo local para o diálogo nativo e restaura o display original do body; a extensão não transmite o documento.

## Complemento #36
`automaticLocalFiles`: booleano em storage.local, ligado por padrão nos builds habilitados; muda em Preferências e some ao remover a extensão. `pdf-return-<tabId>`: URL do PDF de origem somente em storage.session, usada para retorno sem ciclo; consumida no retorno ou removida ao fechar a aba/encerrar sessão. A URL source aparece na aba local do leitor e pode integrar o histórico local do navegador; limpar o histórico para removê-la. Texto/bytes do documento continuam transitórios e não são gravados nesses registros. Acesso file:// é controlado pelo navegador, revogável nos detalhes da extensão. Fontes binárias são recursos públicos do pacote; FontFaces temporários são removidos ao fechar.

## #38 — Imagens
showImages: preferência booleana local; finalidade: optar pela exibição de imagens. Não contém histórico ou conteúdo. URLs das imagens permanecem apenas na memória da sessão e são descartadas ao fechar o leitor. Quando habilitadas, requisições sem Referer vão ao servidor da imagem; o texto continua processado somente no dispositivo.
