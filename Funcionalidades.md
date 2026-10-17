# Funcionalidades documentadas

## Protótipo navegável F3

RF-0001 registra o fluxo demonstrativo. O teste de smoke verifica a navegação local do protótipo; ele não é teste de aceite do MVP.

A página de protótipo demonstra o leitor, controles visuais e seleção de PDF, sem interpretar arquivos.

### Finalidade
Demonstrar os fluxos visuais aprovados antes da implementação da extensão.

### Atores
Pessoa interessada em ler páginas longas e PDFs num navegador Chromium.

### Pré-condições
Abrir `prototype/index.html` num navegador compatível com HTML, CSS e JavaScript.

### Fluxo principal
A pessoa abre o protótipo, escolhe a demonstração e experimenta os controles visuais.

### Validações
O smoke test confirma a navegação e as mudanças visuais locais do protótipo.

### Alternativas e erros
O botão de falha simulada explica que a extração ainda não ocorreu no protótipo.

### Permissões
O protótipo estático não solicita permissões, não acessa rede nem salva dados do navegador.

### Resultados
O fluxo visual pode ser revisado sem representar uma entrega funcional do produto.

## RF-0002 — Leitura local

A extensão Chromium abre artigos web sob ação explícita ou, opcionalmente, em sites que a pessoa autorizou. Extrai e sanitiza o conteúdo em um painel isolado. Lê PDFs selecionados localmente, oferece controles acessíveis, índice, progresso e estimativa, rolagem automática e interface em pt-BR, en e es.

### Finalidade
Permitir ler páginas longas e PDFs sem decoração, com apresentação ajustável e conteúdo mantido no dispositivo.

### Atores
Pessoa leitora numa aba comum de navegador Chromium.

### Pré-condições
Uma página HTTP ou HTTPS está aberta para leitura web. Para PDFs, a pessoa seleciona um arquivo local de até 100 MB e 1.000 páginas.

### Fluxo principal
O service worker injeta sob demanda o script local, extrai e sanitiza o artigo ou abre PDF.js localmente para extrair texto, e apresenta controles no painel isolado. PDFs selecionáveis usam o mesmo painel e os mesmos controles. Tema, fonte, tamanho, largura, entrelinha, alinhamento, índice, progresso, tempo, velocidade e idioma são configuráveis.

### Validações
CA-01 a CA-05 verificam a leitura web, segurança e controles. CA-06 valida PDF com e sem camada de texto, CA-07 valida concessão/removal de permissão específica e CA-08/09 validam idiomas, armazenamento local e ausência de rede.

### Alternativas e erros
Página sem artigo legível mostra mensagem temporária no idioma escolhido. PDF sem camada de texto informa que OCR não está disponível; arquivos maiores que 100 MB ou 1.000 páginas são recusados.

### Permissões
A ativação manual usa `activeTab` e `scripting`. Ativação automática pede uma permissão opcional para a origem escolhida, verifica a autorização antes da injeção e permite removê-la. O manifesto não concede hosts por padrão.

### Resultados
Texto processado não é transmitido nem persistido. Preferências e lista de sites ficam em `chrome.storage.local`; o pacote universal de teste instala manualmente em navegadores Chromium.

## Correção de componentes e barra — #26

A cópia usada pela extração inclui o DOM composto de raízes Shadow DOM abertas, inclusive aninhadas e com slots. A página original não é reescrita: a extensão monta um documento inerte, limita a travessia e sanitiza o resultado com DOMPurify antes de abrir o painel. A cópia rejeita limites excedidos e conteúdo com menos de 80 letras/dígitos úteis; em vez de pontuação ou controles, a pessoa recebe a mensagem de extração indisponível.

Os controles foram agrupados numa barra plana, com tema integral, seleção de tema anunciada, indicador de tamanho e progresso discreto. O título é acrescentado como texto quando falta no corpo. A ativação repetida fecha o painel antes de tentar extrair a página novamente, preservando sua estrutura e foco.

RNs relacionadas: RN-0001 e RN-0002. Os testes adicionais em `tests/regression/reader.spec.ts` cobrem componentes aninhados/slots/restauração, fragmentos vazios, sanitização, tema e altura da barra, além de reflow em 360 px. A evidência e os limites ficam em [[Correcao-26]].

## Tema automático — #30

RN-0002: a opção Auto acompanha o modo claro/escuro do dispositivo usando o mesmo leitor e seus tokens. A preferência local salva é `auto`; o tema resolvido não sobrescreve essa escolha. Mudar o sistema só afeta a apresentação quando Auto está selecionado. O listener é removido ao fechar o leitor. O cenário `#30 RN-0002` verifica sistema claro/escuro, escolha manual, persistência após recarga e layout em 360 px. Não há serviço, dependência, coleta ou permissão nova.

## Layout após reteste — #32

RN-0002: barra com grupos horizontais e paleta neutra, Georgia do sistema como padrão, índice em coluna lateral/painel recolhível, alinhamento `center` e largura `full` persistidos. `tests/regression/layout.spec.ts` verifica aparência estrutural, navegação/rolagem lateral, persistência em 1920 px e teclado em 360 px. A semelhança visual ainda depende de aceite do dono.

## Barra adaptativa — #34

A revisão solicitada pelo dono substitui a quebra da toolbar em várias linhas por uma única linha, com controles visuais e redução progressiva. Temas circulares, Aa com família real, alinhamento por ícones (incluindo direita), Tamanho com valor junto do rótulo, largura exclusivamente percentual e ícones play/imprimir/fechar. Controles recolhidos ficam em listas nomeadas e no painel Mais opções. Veja [[Barra-adaptativa-UI-UX]], [[RN-0005-Barra-adaptativa]] e [[docs-decisoes-ADR-0004-barra-adaptativa]]. Alvos44px, tokens e fundos dos temas preservados; ícones são SVGs locais e estados têm identificação acessível.

## RF-0002 — complemento #36
Barra completa antes do recolhimento, Mais condicional, fontes e Aa renderizados pelos arquivos reais, temas suaves e seleção com sombra. Rolagem nativa com restauração de estilos e posição. HTML/PDF locais entram automaticamente após o acesso file:// ser liberado no navegador, com opção de desligar. PDF retorna ao original sem ciclo. Popup e Preferências redesenhados, sem entrada PDF. [[Leitura-local-e-acabamento]]; ADR-0005; RN-0001 a RN-0005.

### RF-0002 — refinamento editorial #38
Finalidade: preservar a estrutura da notícia e deixar os controles legíveis. Ator: pessoa leitora com artigo extraído. Pré-condição: leitor habilitado no pacote experimental. Fluxo: selecionar ajustes diretos ou compactados; abrir índice hierárquico; opcionalmente ativar imagens. Validações: URLs de imagens seguras, ausência de publicidade identificável, sem scripts/handlers/estilos da origem. Alternativas: imagens ausentes ou bloqueadas mantêm o texto legível; popup exibe erro sem recortar ações. Permissões: nenhuma nova; imagens só consultadas após opt-in. Resultado: leitura em uma coluna com semântica editorial e preferências locais. Rastreio: RN-0001, RN-0002, RN-0004 e RN-0005; tests/regression/editorial-controls.spec.ts (#38), regressões #34 e aceites CA-01–09 preservados. Evidências e limitações em [[Leitura-editorial-e-controles]].

### RF-0002 — identidade e Sobre #40
Finalidade: identificar o produto e oferecer versão/suporte. Ator: pessoa leitora. Pré-condição: extensão instalada. Fluxo: abrir popup/preferências/PDF com a nova identidade; consultar Sobre e acessar o GitHub/guia/issues/versões; trocar idioma e salvar. Validações: links constantes HTTPS, nova aba isolada, ícones locais válidos, mesma estrutura sem recorte em 360 px. Alternativas: links externos dependem de rede; leitura e preferências continuam locais. Permissões: nenhuma nova. Resultado: versão e canais oficiais acessíveis sem perder preferências. Fontes incluem wxt.config.ts, entrypoints/options, entrypoints/ui.css, public/icons, assets/brand e bigbang.toml. Testes: CA-08/CA-09 adaptados somente ao nome aprovado; dois cenários #40 em tests/regression/branding.spec.ts; regressões#38 mantidas.

## Correção #47 — artigos completos e PDF manual
O extrator preserva parágrafos fora de contêineres article, mantendo sanitização e uma única região de artigo. No PDF local, o fluxo é visualizador nativo → ação explícita → leitor → ação repetida/Fechar → visualizador nativo. O controle de automação é exclusivo para HTML. Fragmentos PDF são agrupados por geometria para recompor texto e duas colunas claras, com apresentação em uma coluna. Mesmos limites, permissões, privacidade e erros de RN-0003; ativação revisada em [[RN-0006-PDF-manual]]. Casos #47 em `reader.spec.ts`, `polished-reader.spec.ts` e `pdf-text.spec.ts` cobrem os resultados. A reprodução de artigo é sintética: a URL exata do G1 não foi acessível nesta sessão. A diagramação PDF é heurística; usar o original para layouts complexos. Não há nova API, dado persistido, dependência ou mudança de C4.

## RF-0003 — Controles operacionais
O plano de controle na main é documentado separadamente em [[Bootstrap-producao]]. O inventário do bootstrap não declara que o programa da release já foi promovido.

## #60 — Identificação da versão
A versão mostrada na instalação e em Sobre corresponde à versão numérica do pacote, sem o identificador rc. Prévia é identificada no GitHub; a promoção preserva os bytes. [[Correcao-versao-60]].
