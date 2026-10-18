# L’Essentiel — Produto

> Produto aprovado na Fundação F1 em 15/10/2026. Nome L’Essentiel e identidade visual aprovados pelo dono em 16/10/2026. A entrega atual é a primeira candidata para homologação; modelo de negócio permanece pendente.

## O que é

Extensão de navegador que transforma páginas web e PDFs locais com texto em uma leitura limpa e personalizável, processando o conteúdo no próprio dispositivo.

## Problema e para quem

Páginas cheias de distrações e PDFs técnicos em colunas dificultam leituras longas. O produto oferece uma apresentação simples e consistente, com controles de tipografia, temas e rolagem automática.

## Quem usa e quantos

| Perfil | Quantas pessoas | Com que frequência |
| --- | --- | --- |
| Público geral que lê textos longos | Até 100 no primeiro ano | Em sessões de leitura longa; frequência exata a validar |

## Onde roda

Extensão para navegadores Chromium. Edge e Brave são prioritários; Chrome, Opera e Vivaldi são compatibilidade desejada. Abrange páginas web normais e PDFs locais com texto selecionável. A extensão está publicada na [Chrome Web Store](https://chromewebstore.google.com/detail/l%E2%80%99essentiel/fcenhpjbliogldghnalpcnibefemhdof); o ZIP das Releases continua disponível para instalação manual.

## Login e perfis de acesso

Sem conta ou login no MVP. Preferências e lista de sites automáticos ficam somente neste dispositivo.

## Funciona sem internet?

PDFs locais podem ser lidos sem internet. Páginas web dependem de conexão para abrir/carregar; depois de carregadas, o processamento do conteúdo é local. Nenhum conteúdo é enviado a servidor.

## Dados sensíveis e nível ASVS

| Dado | Tipo (dinheiro, saúde, dado pessoal, outro) | Por que o sistema precisa dele |
| --- | --- | --- |
| Texto da página ou PDF aberto | Pode conter dados pessoais ou de saúde | Processamento transitório para exibir o modo leitura; não persistir nem transmitir o conteúdo |
| Preferências e lista de sites automáticos | Preferências de uso e histórico local de domínios | Personalizar a leitura e ativar o recurso nos sites escolhidos; armazenar só no dispositivo |

**Nível ASVS:** L2, aprovado pelo dono em 15/10/2026. O usuário pode abrir documentos arbitrários que contenham dados pessoais ou de saúde; embora o conteúdo seja processado localmente, a extensão precisa proteger esse acesso e o armazenamento local.

## Integrações obrigatórias

Nenhum serviço externo ou backend. Integração com APIs do navegador e leitura local de PDFs. Tecnologias específicas serão escolhidas na F2.

## Orçamento mensal de hospedagem

R$ 0 previsto para hospedagem, pois não há servidor no escopo. Custos eventuais de publicação nas lojas devem ser verificados antes da distribuição.

## O que o dono já domina

TypeScript. Preferência por implementação simples e rápida; stack ainda depende da F2.

## Prazo do primeiro uso real

MVP completo do plano solicitado para hoje, 15/10/2026. O plano original estimava cerca de três meses; o prazo mais recente do dono prevalece como meta e precisa ser reavaliado diante dos portões da Fundação.

## Escopo do MVP

Ativação por ícone, atalho e menu de contexto; extração de páginas; layout em coluna única; preservação de estrutura, tabelas e código; três fontes; quatro temas e tema automático; ajuste de tamanho, largura, entrelinha e alinhamento; índice lateral; tempo de leitura; rolagem automática; PDF local com texto selecionável; preferências locais; pt-BR, en e es; fallback para extração malsucedida. Requisitos de privacidade, acessibilidade, compatibilidade e desempenho conforme o plano aprovado.

## Fora do escopo inicial

Leitura em voz alta, OCR de PDFs digitalizados, anotações/destaques/exportação, Firefox e Safari, sincronização entre dispositivos, conta de usuário e serviços que transmitam conteúdo. O nome L’Essentiel está definido; o modelo de negócio permanece decisão futura.

## Histórico de mudanças

| Data | O que mudou | ADR |
| --- | --- | --- |
| 2026-10-15 | Produto e ASVS L2 aprovados pelo dono; decisões técnicas delegadas até o pacote de teste | — |

## Rebranding #40 — 16/10/2026
Nome exibido: L’Essentiel. Slug e repositório: lessentiel / BrunodosSantosVaz/lessentiel. Ícones fornecidos pelo dono, em variantes clara/escura. Preservar preferências existentes e as correções de leitura. Preferências passam a informar versão, licença, processamento local e canais do projeto. Nome aplicado a todas as telas/manifesto/menus; detalhes em [[Identidade-L-Essentiel]].
