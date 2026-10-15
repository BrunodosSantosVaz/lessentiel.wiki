# Correção #26 — leitura em componentes e barra

## Problema confirmado

O dono reprovou o ZIP experimental 0.1.0 no Edge: a matéria do MSN abria só pontuação e o controle de continuar. A inspeção do documento público mostrou 37 caracteres no `article` do DOM leve e aproximadamente 3.700 caracteres no Shadow DOM aberto do componente `CP-ARTICLE`. O extrator clonava apenas o DOM leve. Nenhum conteúdo da referência privada de design foi incluído no projeto.

## Reprodução e correção

O commit `512aed2` contém somente testes de regressão, com dados fictícios fora de `tests/aceite/`. A execução anterior à correção reproduziu cinco falhas; o cenário editorial de referência passou, como no comportamento anterior: perda de texto em componentes/slots, fragmento vazio aceito, sanitização em componente sem conteúdo extraído e barra com 235 px no desktop / 621 px em 360 px.

O commit de implementação `f8b588a` monta uma cópia inerte da árvore composta, mantém a sanitização, rejeita fragmentos sem texto útil, restaura a página ao fechar e agrupa os controles numa barra com tema integral. O documento original, suas raízes e slots permanecem intactos.

## Rastreabilidade

| Regra | Arquivos | Cenários adicionais |
| --- | --- | --- |
| RN-0001 | `extract-article.ts`, `reader.content.ts`, `reader-panel.ts` | Shadow DOM aninhado/slots/restauração, fragmento vazio e sanitização |
| RN-0002 | `reader-panel.ts`, `reader-style.ts` | Barra compacta/estado de tema e layout de 360 px |

Os cenários adicionais ficam em `tests/regression/reader.spec.ts`. O runner padrão `npm run test:acceptance` executa também essa regressão. Os nove cenários existentes do épico #15 permanecem intactos.

## Evidência e limites

Em Chromium automatizado, passaram nove critérios de aceite e oito cenários de regressão; tipos, lint e arquitetura passaram. A página pública informada pelo dono foi aberta sem dados de sessão, e a extensão extraiu cerca de 3.400 caracteres em 15 parágrafos. A leitura, a troca de tema e o fechamento também foram conferidos no Edge 155.0.4283.45 do Windows, em perfil isolado. A barra medida ficou em aproximadamente 125 px num viewport de 1.440 px. Esses números são uma observação da página naquele momento, não uma garantia para todo site.

Os testes permanentes usam conteúdo sintético e build com permissões de teste. O ZIP experimental precisa ser compilado sem esse modo, inspecionado e testado novamente no Edge. A validação humana do novo pacote, a revisão do PR e o `gate` do SHA final continuam pendentes até seus registros; esta página não declara release publicada.

## Preservação editorial

A revisão independente identificou que recriar somente `title`/`base` removia metadados usados pelo Readability. A correção preserva seletivamente metadados inertes e até dez blocos JSON-LD de no máximo 100.000 caracteres, sem executá-los; o orçamento total de caracteres é compartilhado com o corpo. Dois cenários verificam títulos editoriais por meta e JSON-LD, e outro recusa cópia acima do limite de cinco milhões de caracteres. Os oito cenários finais incluem essas regressões adicionais.

A primeira tentativa de PR (#27) foi recusada pela ordem do commit de teste (configuração fora dos caminhos permitidos). Seu histórico foi preservado, sem force; a branch substituta tem o primeiro commit somente de testes. A configuração e a correção vêm no segundo.
