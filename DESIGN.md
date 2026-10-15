# Leitor Limpo — Design

> F3 aprovada por delegação do dono em 15/10/2026, dentro do limite até um pacote compilado para teste. Identidade visual provisória para o protótipo local; nome comercial segue pendente de validação.
>
> **FE-01:** a interface usa apenas os tokens abaixo; os quatro temas de leitura são tokens semânticos da área de conteúdo.

## Identidade

- **Nome visual provisório:** Leitor Limpo.
- **Símbolo:** livro aberto com luz sobre as páginas, sugerindo leitura sem distrações.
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

## Histórico de mudanças

| Data | O que mudou | ADR |
| --- | --- | --- |
| 2026-10-15 | Identidade, tokens AA, padrões e protótipo inicial | — |
| 2026-10-15 | Quatro temas de leitura, fontes WOFF2 offline e licenças OFL no pacote | — |
