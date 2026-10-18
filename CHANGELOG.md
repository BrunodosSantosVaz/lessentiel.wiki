# Changelog

Mudanças relevantes do L’Essentiel. Versões seguem SemVer; esta página usa as categorias Keep a Changelog.

## [Não lançado]

### Adicionado

- Leitura local de artigos com extração Readability e sanitização DOMPurify, ativada pelo popup, atalho ou menu de contexto.
- Tema automático que acompanha o sistema e temas manuais branco, sépia, escuro e preto; fontes Literata, Atkinson Hyperlegible Next e Lexend incluídas no pacote.
- Ajustes locais de tamanho, largura, entrelinha e alinhamento; índice, progresso, estimativa de tempo e rolagem automática com respeito a movimento reduzido.
- Abertura local de PDFs com texto selecionável; mensagens para PDFs digitalizados, inválidos ou acima dos limites.
- Preferências e sites automáticos neste dispositivo, com permissões opcionais específicas e removíveis.
- Interface em português do Brasil, inglês e espanhol; ZIP experimental universal para instalação manual em Chromium.

### Segurança

- Processamento de textos sem backend, conta ou telemetria; fontes e worker PDF.js locais.
- Build experimental separado do adaptador de testes e de suas permissões sintéticas; recurso normal ainda desligado enquanto aguarda homologação.

A primeira release ainda não foi publicada. A suíte de aceite passou em Chromium; as limitações da evidência e o roteiro da candidata estão em [[Aceite-do-MVP]].

### Corrigido

- Leitura de artigos já carregados em componentes com Shadow DOM aberto, incluindo o caso relatado do MSN.
- Preservação de títulos/autores de metadados e JSON-LD como dados inertes, com sanitização e limites de cópia.
- Rejeição de fragmentos sem texto útil, restauração na reativação e barra compacta com tema integral.

Correção #26 integrada pelo PR #28. A primeira release permanece pendente de homologação e dos portões de entrega.

- Complemento #32: barra com direção visual da referência, índice em coluna lateral e painel móvel, alinhamento centralizado e largura total persistidos; Georgia do sistema como fonte inicial.

- Barra em uma linha com redução progressiva, temas circulares, prévias Aa e alinhamento por ícones/listas; largura apenas percentual, menu de ajustes, play/pausa e impressão local do artigo (#34, ainda em validação).

## 0.1.0 experimental — complemento #36
Corrigidos fontes reais/Aa, recolhimento prematuro e rolagem concorrente. Sépia/Escuro suaves e seleção com sombra. Ativação automática de HTML/PDF locais com acesso do navegador, retorno ao PDF original e controle de automação. Popup e Preferências refeitos, sem Abrir PDF no menu. Sem release de produção.

## Não publicado — #38
- Controles diretos sem setas duplicadas; menus compactos abrem para baixo.
- Tamanho segmentado em porcentagem e índice com níveis de títulos.
- Exibição opcional de imagens editoriais, com anúncios identificáveis removidos.
- Semântica de citações e HTML editorial em uma coluna.
- Dimensões e ações do popup revisadas.

Implementado e validado no Chromium da CI (9 aceites, 36 regressões); revisão independente e homologação do dono são portões separados. Não constitui release publicada.

## 0.1.0-rc.1 — Candidata para homologação
- Nova identidade L’Essentiel e ícones fornecidos em variantes clara/escura.
- Informações do sistema, versão, licença e links oficiais nas Preferências, em três idiomas.
- Repositório lessentiel, README com identidade e documentação atualizada.
- Inclui barra responsiva corrigida, índice hierárquico, imagens editoriais opcionais, citações e popup nativo sem recortes da #38.

Publicação da candidata e digest devem ser conferidos após o workflow; não equivale a homologação ou produção estável.

## [0.1.0] - 2026-10-16

### Adicionado

- Extração segura de páginas (#23)
- Controles acessíveis de leitura (#24)
- PDF local, permissões e idiomas (#25)
- Completar tema automático do leitor (#31)
- Barra de leitura em uma linha com menu adaptativo (#35)
- Leitura local automática, fontes reais e interface refinada (#37)
- Aplica a marca L’Essentiel e informações do sistema (#41)

### Corrigido

- Corrigir leitura em componentes e compactar a barra (#28)
- Índice lateral, texto centralizado e largura total (#33)
- Corrigir controles e leitura editorial (#39)

## [0.1.0-rc.2] — Candidata para homologação

### Corrigido
- Preservação do corpo de artigos com parágrafos irmãos de um contêiner article de cabeçalho (#47).
- PDFs locais abrem primeiro no visualizador nativo e alternam manualmente entre original e leitor.
- Recomposição de linhas, parágrafos e duas colunas claras de PDF, com exibição em uma coluna.

### Alterado
- Preferência de abertura automática nomeada para HTML local; PDFs exigem ativação explícita.

A candidata será publicada após CI e revisão independente. Conferir versão/digest na release; homologação humana e produção estável continuam pendentes. A URL exata do G1 não pôde ser acessada nesta sessão; a reprodução automatizada é sintética.

### Preparação operacional #52
- Controles de produção e inventário completo reunidos após manutenção PR50.
- Flag de produção autorizada pelo dono após homologação da rc.2; nenhuma alteração do código do leitor.
- Nova candidata rc.3 necessária pelos metadados; publicação estável continua pendente dos portões.

## Publicação confirmada —0.1.0
Produção em 17/10/2026, run 39001345753 concluído com sucesso, aprovação humana do ambiente production. Promovidos os mesmos bytes da rc.4; sem reconstrução. Correções G1/PDF manual e rebranding incluídos. A manutenção documental posterior conserva a cópia canônica do ícone e não altera o ZIP distribuído.

## Publicação na Chrome Web Store
A versão 0.1.1 foi publicada na [Chrome Web Store](https://chromewebstore.google.com/detail/l%E2%80%99essentiel/fcenhpjbliogldghnalpcnibefemhdof) em 18/10/2026. O pacote e o código do leitor não mudaram por essa publicação.

## [0.1.1]

### Corrigido
- Versão instalada e Sobre exibem a versão estável, sem o sufixo rc da candidata (#60).
- Regressão de versão acompanha a versão numérica do pacote e exige correspondência exata.
