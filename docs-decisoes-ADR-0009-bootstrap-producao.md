# ADR-0009 — Bootstrap do controle de entrega na main

Estado: proposto para revisão independente; implementação operacional autorizada pelo pedido de produção do dono.

## Contexto e decisão
Em 17/10/2026 o dono disse “perfeito pode colcoar em produção” após a rc.2. A main permanece na Fundação inicial, com nome mla, perfil deploy, Project0 e workflows da origem Big Bang. A release já possui compiled/lessentiel/Project33 e aplicação validada. O PR46 falha em HTTP307 ao modificar labels pelo nome antigo.

Corrigir por maintenance/49-bootstrap-production a partir da main, com posse e PR. Copiar bigbang.toml e autonomy.toml exatamente da release, gerar arquivos somente por bb generate --pipeline e conferir bb verify. Manter comandos de stack e scanners. A regra original do comando.sh adia comandos quando nenhum caminho do artefato existe; não se cria uma exceção nova. Nenhum arquivo de entrypoints/src/public/package/wxt é introduzido nessa manutenção. A aplicação continua reservada à promoção da release.

O manifesto desta manutenção inventaria exclusivamente o plano de controle implementado na main (RF-0003); as páginas do produto na Wiki continuam preservadas e descrevem a candidata. O manifesto completo da aplicação permanece na release e volta à main junto da publicação. O contrato de produção registra gates de CI, candidata, segurança e builtin; componentes de servidor são não aplicáveis por inexistência no escopo.

## Consequências
A manutenção regulariza a main sem promover programa ou ampliar autonomia. Flags e documentação operacional da release precisam de atualização e uma candidata posterior, exigida pela igualdade de SHA. A ordem de produção do dono vale como decisão humana; o ambiente production continua com aprovação pela interface e a janela contratual não é modificada. Não usar push direto, force, alteração de tag, dispensa de gate ou edição do framework.
