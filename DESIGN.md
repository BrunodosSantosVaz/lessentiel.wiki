# L’Essentiel — Design

> F3 aprovada por delegação do dono em 15/10/2026, dentro do limite até um pacote compilado para teste. Identidade atual fornecida/aprovada pelo dono no rebranding #40 em 16/10/2026; os registros anteriores permanecem como histórico.
>
> **FE-01:** a interface usa apenas os tokens abaixo; os quatro temas de leitura são tokens semânticos da área de conteúdo.

## Identidade

- **Nome visual:** L’Essentiel.
- **Símbolo:** livro aberto em traço contínuo dentro de um quadrado arredondado, fornecido pelo dono.
- **Logo:** `assets/brand/logo.svg`.
- **Ícone global:** `assets/brand/icon.svg`; variações PNG 16, 32, 48 e 128 px em `public/`, usados pelo protótipo e pela extensão.
- **Uso:** ícone quadrado com cantos suaves, legível a 16 px; logo horizontal em fundo claro. Não recolorir o símbolo nem aplicar sombra.

## Paleta e contraste

Contrastes calculados pela fórmula WCAG 2.2 sobre as cores indicadas. Texto normal supera 4,5:1; componentes e bordas funcionais superam 3:1.

| Token | Valor | Uso | Contraste |
| --- | --- | --- | --- |
| `--cor-fundo` | `#F7F8F6` | Fundo da interface | — |
| `--cor-superficie` | `#FFFFFF` | Cartões, barra e controles | — |
| `--cor-texto` | `#17332E` | Texto principal | 12,7:1 sobre fundo |
| `--cor-suave` | `#50635F` | Texto secundário | 6,0:1 sobre fundo |
| `--cor-primaria` | `#075E54` | Ação principal, link e progresso | 7,7:1 sobre branco |
| `--cor-erro` | `#A61B1B` | Erro e falha | 7,5:1 sobre branco |
| `--cor-sucesso` | `#176B3A` | Sucesso | 6,6:1 sobre branco |
| `--cor-alerta` | `#754500` | Aviso | 7,4:1 sobre `#FFF4DC` |
| `--cor-linha` | `#65736E` | Limites que precisam ser percebidos | 4,7:1 sobre fundo |
| `--cor-foco` | `#174EA6` | Anel de foco | 7,9:1 sobre branco |
| `--cor-acento` | `#F3C76A` | Detalhe decorativo do ícone | Uso decorativo, nunca texto |

Temas do texto: Branco `#FFFFFF` / `#1A1A1A`; Sépia `#F4ECD8` / `#342D22`; Escuro `#1E1F22` / `#D4D4D4`; Preto `#000000` / `#E6E6E6`. Links no texto usam `#075E54` no claro e `#8AB4F8` no escuro; contraste mínimo 4,5:1.

## Tipografia

| Token | Família | Tamanho | Peso | Altura de linha |
| --- | --- | --- | --- | --- |
| `--fonte-titulo` | Literata, com Georgia e serif do sistema como fallback | 2rem; escalável | 700 | 1,2 |
| `--fonte-corpo` | Literata, Georgia, serif do sistema | 1,25rem padrão; 0,875–2rem | 400 | 1,6 |
| `--fonte-interface` | system-ui, sans-serif | 1rem | 400/600 | 1,5 |
| `--fonte-codigo` | ui-monospace | 0,9rem | 400 | 1,5 |

A interface usa system-ui nos controles e inclui Literata, Atkinson Hyperlegible Next e Lexend em WOFF2 para leitura totalmente offline. Os arquivos Latin e Latin Extended e as licenças SIL Open Font License acompanham a extensão em `fonts/`; as três famílias estão disponíveis no seletor do leitor.

## Espaçamento, raio e sombra

| Token | Valor |
| --- | --- |
| `--espaco-1` … `--espaco-6` | 4, 8, 12, 16, 24 e 32 px |
| `--raio-padrao` | 14 px |
| `--sombra-padrao` | 0 12px 35px com opacidade baixa; remover em `prefers-reduced-motion` e alto contraste |
| `--alvo-toque` | 44 × 44 px mínimo |
| `--foco` | Anel sólido 3 px, deslocado 2 px |

## Ícones

Ícone global SVG próprio; outros controles usam texto curto junto do símbolo. Todo controle só com ícone tem `aria-label`, estado anunciado e foco visível. Sem biblioteca adicional de ícones no MVP.

## Componentes base

| Componente | Quando usar |
| --- | --- |
| Botão primário | Abrir modo leitura ou selecionar PDF |
| Botão secundário | Índice, tema, tipografia e ajustes |
| Campo de formulário | Preferências com rótulo visível ou associado |
| Toolbar | Ações de leitura; quebra em telas estreitas |
| Índice lateral | Navegar entre 3+ títulos; recolhível |
| Modal | Confirmar ação destrutiva; nunca `alert()`/`confirm()` |
| Aviso acessível | Carregamento, falha e sucesso via `aria-live` |

## Padrões de tela

| Situação | Padrão |
| --- | --- |
| Lista/entrada | Página inicial com abrir demonstração e escolher PDF local |
| Formulário | Preferências em controles rotulados, valores e limites anunciados |
| Detalhe/leitura | Toolbar fixa, índice recolhível e coluna centralizada |
| Vazio | Mensagem clara com ação de abrir página ou escolher PDF |
| Erro | Explicar falha da extração e oferecer selecionar área ou usar página inteira |
| Carregando | Mensagem curta enquanto conteúdo local é preparado |
| Sucesso | Conteúdo em coluna única, tempo estimado e progresso |

## Responsividade

Usável a partir de 360 px, sem rolagem horizontal geral; toolbar quebra em linhas e controles secundários migram para “Mais”. Coluna de leitura ocupa a largura disponível com margem de 16 px. Área de toque de no mínimo 44 × 44 px.

## Acessibilidade

WCAG 2.2 AA: contraste mínimo 4,5:1 para texto normal e 3:1 para elementos visuais; navegação por teclado, foco visível, rótulos acessíveis, leitura sem depender de cor, `aria-live` para estado e respeito a `prefers-reduced-motion`. Temas de leitura contrastantes, com ajuste de fonte até 32 px.

## Formatos pt-BR

Data `15/10/2026`; hora `14:05` no fuso do usuário; moeda `R$ 1.234,56`; números `1.234,5`; idioma inicial da interface `pt-BR`.

## Protótipo

Arquivo navegável `prototype/index.html` no PR F3. Demonstra entrada, abertura de leitor, troca de fonte/tema/tamanho, índice, rolagem automática, seleção local de PDF e fallback da extração. O preview de rede social está em `assets/social-preview.png`; upload ao GitHub permanece pendente, pois exige a tela de configurações.

## Revisão da barra de leitura — #26

Em 15/10/2026, após testar o pacote no Edge, o dono pediu uma barra semelhante à referência HTML local que apresentou: grupos compactos, bordas discretas e foco no texto. Esta revisão foi solicitada expressamente na conversa; não altera a identidade, as famílias tipográficas nem os limites de tamanho já aprovados.

- A barra é plana, sem cartão ou sombra, com grupos de tema, fonte, tamanho, largura, entrelinha e alinhamento. Controles de índice, rolagem, velocidade e PDF ficam numa linha auxiliar.
- Tema branco, sépia, escuro e preto se aplica ao fundo da tela inteira, à barra e ao texto. A seleção do tema tem `aria-pressed`, fundo invertido e foco visível.
- Preservar `--raio-padrao: 14px`, `--alvo-toque: 44px` e os espaços de 4, 8, 12, 16, 24 e 32 px. A borda dos controles passa a 1 px e o progresso a 2 px.
- Tipografia da barra: system-ui, 14 px nos controles e 12 px em rótulos/metadados. O corpo mantém Literata e as alternativas offline. No Windows, a família da interface é resolvida pelo sistema.
- Token de texto auxiliar de leitura: `--leitura-suave` usa `#50635F` no claro/sépia e `#B8C1BD` no escuro/preto. O foco escuro usa `#8AB4F8`; texto e limites mantêm contraste perceptível.
- Em 360 px, os grupos se reorganizam em duas colunas, sem rolagem horizontal geral, mantendo os alvos de 44 px. O índice é recolhível; a altura efetiva da barra orienta o deslocamento dos títulos.
- O título extraído aparece no início do artigo quando o extrator não o inclui no corpo. A marcação e os controles da página original não são reutilizados como interface da extensão.

A referência contém informação de terceiros e foi usada somente para direção visual; seu texto, arquivo e dados não fazem parte do repositório nem desta Wiki. Consulte [[docs-decisoes-ADR-0002-leitura-componentes]] e [[Correcao-26]].

## Tema automático — #30

A opção **Auto** completa o tema automático previsto no escopo aprovado do épico #15. Seu nome acessível é “Tema Automático” e a dica é “Automático” em pt-BR; o texto visual curto mantém a barra compacta. Quando selecionada, resolve branco ou escuro conforme `prefers-color-scheme` e acompanha mudanças em tempo real. O estado selecionado continua em Auto, sem transformar a preferência salva em um tema manual.

Os quatro temas manuais e o padrão inicial branco permanecem. Uma escolha manual prevalece sobre o sistema. Em 360 px, os botões de tema usam o token de 8 px no espaço horizontal, preservando alvos de 44 px e ausência de rolagem horizontal. O listener de tema do sistema é removido ao fechar o leitor.

## Histórico da revisão

| Data | O que mudou | ADR |
| --- | --- | --- |
| 2026-10-15 | Identidade, tokens AA, padrões e protótipo inicial | — |
| 2026-10-15 | Quatro temas de leitura, fontes WOFF2 offline e licenças OFL no pacote | — |
| 2026-10-15 | Barra compacta e tema integral solicitados pelo dono após teste no Edge | ADR-0002 |
| 2026-10-15 | Opção Auto prevista no MVP, persistência e mudança do sistema | Escopo do épico #15 |

## Revisão solicitada no reteste — #32

O dono confirmou que o texto abriu, mas reiterou a identidade visual do modelo, o índice lateral, o alinhamento centralizado e a largura até 100%. Esta solicitação explícita substitui a interpretação visual da primeira correção.

- Barra plana com rótulos ao lado dos controles no desktop, superfície neutra, tipografia de interface `"Segoe UI", system-ui, -apple-system, Arial, sans-serif` e grupos discretos. Em 360 px, rótulos quebram acima dos controles para preservar os alvos de toque.
- Corpo inicial em Georgia, com fallback Times New Roman/serif do sistema, como na referência. Literata, Atkinson Hyperlegible Next e Lexend continuam disponíveis offline; preferências salvas são preservadas.
- Tokens de leitura clara: texto `#222222`, auxiliar `#6B6B6B`, links `#1A4FB4`; divisores decorativos `#E3E3E3` e limites funcionais `#858585`. Sépia: auxiliar `#70624F`, links `#7A4B12`, divisor `#E0D4B8`. Temas escuros: auxiliar `#AAAAAA`, divisores `#3E3E3E`/`#333333`. Fundos dos quatro temas preservados. H2 ganha divisor fino, como no modelo.
- Índice de 260 px em coluna à esquerda, fora da toolbar, com rolagem própria e posição sticky sob a barra. Até 900 px, painel lateral de até 320 px, limitado à janela; link recolhe o painel. Escape recolhe o índice antes de fechar o leitor; foco retorna ao botão de abertura.
- Alinhamentos À esquerda, Centralizado e Justificado. A largura vai de 560 a 1.000 px e o último passo usa **100% da área disponível**, sem teto fixo em pixels; respeita margens e espaço reservado ao índice. Ambas escolhas persistem localmente.
- Preservados 44 px de alvo, raio de 14 px e os fundos dos temas vinculados aos aceites existentes. A referência usa raio de 6 px e alvos menores; não se declara cópia pixel a pixel. Nenhum teste de aceite existente foi alterado para acomodar a revisão.

Referência privada utilizada somente para observar estilos; nenhum texto ou dado do arquivo foi copiado. Consulte [[docs-decisoes-ADR-0003-layout-leitura]].

## Barra adaptativa — #34

A revisão solicitada pelo dono substitui a quebra da toolbar em várias linhas por uma única linha, com controles visuais e redução progressiva. Temas circulares, Aa com família real, alinhamento por ícones (incluindo direita), Tamanho com valor junto do rótulo, largura exclusivamente percentual e ícones play/imprimir/fechar. Controles recolhidos ficam em listas nomeadas e no painel Mais opções. Veja [[Barra-adaptativa-UI-UX]], [[RN-0005-Barra-adaptativa]] e [[docs-decisoes-ADR-0004-barra-adaptativa]]. Alvos44px, tokens e fundos dos temas preservados; ícones são SVGs locais e estados têm identificação acessível.

## Acabamento solicitado — #36

Esta revisão substitui os detalhes anteriores da #34 onde houver conflito. Mais só aparece quando os controles normais não cabem. Metadados saem da barra e ficam acima do artigo. Temas Sépia #FAF7F0 / #342D22 e Escuro #292A2D / #D4D4D4; sombras de seleção rentes (0 0 0 1px com 24% da cor do texto e 0 1px 4px #00000014), sem anel afastado, com foco de teclado preservado. Fontes Aa usam os arquivos reais registrados no documento. Leitura usa scroll nativo e restauração da origem.

Popup/preferências compartilham entrypoints/ui.css: superfície #FFFFFF, canvas #F7F8F6, texto #222222, auxiliar #62686A, divisor #E3E6E2, ação #075E54 e foco #174EA6; tema de interface escuro com superfície #292A2D, canvas #202124, texto #E3E5E7, auxiliar #B5BABD, divisor #42464A, ação #8FD4C5 e texto da ação #14352E. Controles com raio 10 px, campos 8 px e cartões 16 px; alvos de 44 px, grid de cartões em duas colunas e uma coluna até 640 px. Essa mudança de design foi pedida pelo dono. [[Leitura-local-e-acabamento]] e [[docs-decisoes-ADR-0005-leitura-local]].

## Revisão editorial e dos controles — #38
Solicitação explícita do dono em 16/10/2026; substitui as descrições anteriores conflitantes. Seletores só mostram seta quando compactados; desktop usa opções diretas. Controle segmentado − Aa 100% +, com alvos de 44px e porcentagem relativa ao padrão de 20px. Índice usa listas aninhadas e recuo de 16px por nível. Citações têm filete lateral, respiro e itálico; tabelas, listas, figuras e código usam os tokens existentes e permanecem em coluna única. Popup com largura de 360px (320px em janela estreita), ação principal integral e mensagens que quebram linha. Nenhuma cor nova. Consulte [[Leitura-editorial-e-controles]] e [[docs-decisoes-ADR-0006-leitura-editorial]].

## Identidade L’Essentiel — #40 (vigente)
Nome com apóstrofo tipográfico: **L’Essentiel**; slug ASCII: **lessentiel**. Os arquivos originais foram copiados antes de seu uso: public/icons/light e public/icons/dark, PNG 16/19/32/38/48/96/128 e SVG. Manifesto usa a variante clara; picture adapta popup, preferências e PDF ao esquema do navegador. Fontes dos ícones preservadas em assets/brand/icon.svg e icon-dark.svg; wordmarks e banners vetoriais claros/escuros em assets/brand. Nenhuma nova fonte externa.

Tokens vigentes da interface: superfície #FFFFFF, canvas #F5F5F7, texto/ação #2C2E3C (tinta do ícone fornecido), auxiliar #626470, divisores #E3E6E2 e foco #174EA6. Variante escura: superfície #1F2130, canvas #181A25, texto #E3E5E7, auxiliar #B5BABD, divisor #42464A, ação #E4E4EA com texto #1F2130. Ícone claro usa papel #F1F1F4 e tinta #2C2E3C; escuro usa #1F2130/#E4E4EA. Temas do artigo, seus fundos e controles permanecem como aprovados nas revisões anteriores. Marca: Georgia/Times New Roman/serif do sistema via --brand-font, 22px na UI e 24px no Sobre; interface segue Segoe UI/system-ui.

A seção Sobre fica depois da ação Salvar, sem deslocar essa ação para baixo das informações institucionais. Exibe versão nativa do pacote, MIT, processamento no dispositivo e autoria; links GitHub, documentação, problemas e versões têm alvos de 44 px, quebra responsiva e noopener/noreferrer. O README recebe banner e acesso à candidata/guia, sem copiar o manual para a raiz. Consulte [[docs-decisoes-ADR-0007-identidade-lessentiel]].

No popup nativo, a tipografia usa alturas de linha inteiras para evitar arredondamento da janela: corpo 24px, marca/título 28px e ação 22px. Áreas de toque continuam com pelo menos 44px.
