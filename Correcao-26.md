# Correção #26 — leitura em componentes e barra

## Problema confirmado

O dono reprovou o ZIP experimental 0.1.0 no Edge: a matéria do MSN abria só pontuação e o controle de continuar. A inspeção do documento público mostrou 37 caracteres no `article` do DOM leve e aproximadamente 3.700 caracteres no Shadow DOM aberto do componente `CP-ARTICLE`. O extrator clonava apenas o DOM leve. Nenhum conteúdo da referência privada de design foi incluído no projeto.

## Reprodução e correção

O commit `44e7265` adicionou cinco cenários com dados fictícios fora de `tests/aceite/`. A execução anterior à correção falhou nos cinco: perda de texto em componentes/slots, fragmento vazio aceito, sanitização em componente sem conteúdo extraído e barra com 235 px no desktop / 621 px em 360 px.

O commit de implementação `2ed4d83` monta uma cópia inerte da árvore composta, mantém a sanitização, rejeita fragmentos sem texto útil, restaura a página ao fechar e agrupa os controles numa barra com tema integral. O documento original, suas raízes e slots permanecem intactos.

## Rastreabilidade

| Regra | Arquivos | Cenários adicionais |
| --- | --- | --- |
| RN-0001 | `extract-article.ts`, `reader.content.ts`, `reader-panel.ts` | Shadow DOM aninhado/slots/restauração, fragmento vazio e sanitização |
| RN-0002 | `reader-panel.ts`, `reader-style.ts` | Barra compacta/estado de tema e layout de 360 px |

Os cenários adicionais ficam em `tests/regression/reader.spec.ts`. O runner padrão `npm run test:acceptance` executa também essa regressão. Os nove cenários existentes do épico #15 permanecem intactos.

## Evidência e limites

Em Chromium automatizado, passaram nove critérios de aceite e cinco cenários de regressão; tipos, lint e arquitetura passaram. A página pública informada pelo dono foi aberta sem dados de sessão, e a extensão extraiu cerca de 3.400 caracteres em 15 parágrafos. A barra medida ficou em aproximadamente 125 px num viewport de 1.440 px. Esses números são uma observação da página naquele momento, não uma garantia para todo site.

Os testes permanentes usam conteúdo sintético e build com permissões de teste. O ZIP experimental precisa ser compilado sem esse modo, inspecionado e testado novamente no Edge. A validação humana do novo pacote, a revisão do PR e o `gate` do SHA final continuam pendentes até seus registros; esta página não declara release publicada.
