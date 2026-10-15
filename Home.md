# Leitor Limpo

Extensão Chromium para leitura local e acessível de páginas web e PDFs com texto selecionável. Nenhum texto é enviado a servidores.

- [[Produto|PRODUTO]] · [[Tecnologia|STACK]] · [[Arquitetura|docs-arquitetura-C4]] · [[Design|DESIGN]]
- [[Requisitos|Requisitos]] · [[Funcionalidades|Funcionalidades]] · [[Uso e instalação|Uso-e-instalacao]]
- [[Referências|Referencias]] · [[Segurança e privacidade|Seguranca-e-privacidade]] · [[Operação|Operacao]] · [[Histórico|Historico]]

**Estado documentado:** versão interna 0.1.0, código `5c7c4dd` da tarefa #34, em 15/10/2026. O MVP e as correções anteriores estão na develop. A barra adaptativa passou em nove cenários de aceite e vinte e uma regressões de Chromium; o Edge 155 foi conferido em perfil isolado. O ZIP experimental está disponível por compilação local; a primeira release e a homologação visual ainda estão pendentes. Não há publicação em lojas.

[[Análise de UI/UX e capturas da barra adaptativa|Barra-adaptativa-UI-UX]] · [[Regra da barra e impressão|RN-0005-Barra-adaptativa]]

## Guias de uso

- [[Instalar e abrir uma página ou PDF|Uso-e-instalacao]]
- [[Privacidade e permissões|Seguranca-e-privacidade]]

## Referências de entrega

- [[Critérios, evidências e limites dos testes|Aceite-do-MVP]]
- [[Changelog|CHANGELOG]] · [[Inventário de dados|Inventario-de-dados]] · [[Glossário|Glossario]] · [[Memória de execução|Memoria]]
- [Project público #33](https://github.com/users/BrunodosSantosVaz/projects/33) · [Releases](https://github.com/BrunodosSantosVaz/mla/releases)

O pacote experimental corrigido aguarda novo teste do dono no Edge. [[Correção e evidências|Correcao-26]] · [[Decisão da correção|docs-decisoes-ADR-0002-leitura-componentes]].

![Leitor no Edge com texto fictício — pacote experimental](assets/toolbar-1920.png)
