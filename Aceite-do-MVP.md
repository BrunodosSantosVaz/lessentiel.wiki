# Aceite do MVP de leitura local

## Versão e evidência

Conferência inicial da tarefa [#21](https://github.com/BrunodosSantosVaz/lessentiel/issues/21), em 15/10/2026, sobre o código `a5a9041` da `develop` (versão interna 0.1.0). O épico [#15](https://github.com/BrunodosSantosVaz/lessentiel/issues/15) aguarda candidata e homologação; este relatório não declara publicação em produção.

A CI do PR #31 executou CA-01 a CA-09: **9 passaram**, mais **8 regressões da #26 e uma da #30 passaram**, sem marcas de pendência, em Chromium Playwright 156. Tipos, lint e limites arquiteturais também passaram. `bb verify` e a validação documental passaram. `npm ci` informou zero vulnerabilidades na auditoria npm; isso não substitui os scanners e o `gate` de cada PR.

## Matriz critério → regra → teste → entrega

Todos os cenários abaixo estão em `tests/aceite/15-leitor-limpo/reader.spec.ts`. A suíte foi escrita na tarefa #16, PR #22. A tarefa #17 repetia esse escopo e foi cancelada após a execução da suíte existente; nenhum teste de aceite foi reescrito nesta consolidação.

| Critério | Regra | Nome do cenário | Tarefa / PR de implementação |
| --- | --- | --- | --- |
| CA-01 | RN-0001 | ativa e preserva a estrutura do artigo | #18 / #23 |
| CA-02 | RN-0001 | neutraliza conteúdo hostil | #18 / #23 |
| CA-03 | RN-0002 | aplica e persiste controles locais | #19 / #24 |
| CA-04 | RN-0002 | navega pelo índice e mostra o tempo restante | #19 / #24 |
| CA-05 | RN-0002 | inicia, pausa e ajusta a rolagem automática | #19 / #24 |
| CA-06 | RN-0003 | abre PDF local com texto selecionável | #20 / #25 |
| CA-07 | RN-0003 | pede permissão específica para ativação automática | #20 / #25 |
| CA-08 | RN-0004 | apresenta a interface nos três idiomas | #20 / #25 |
| CA-09 | RN-0004 | carrega como extensão local sem backend | #20 / #25 |

## Limites da evidência

- CA-01 mede a ativação de uma página sintética e confere o registro do menu e o atalho no manifesto. Não mede todas as páginas nem automatiza o gesto nativo de menu/atalho do navegador.
- CA-02 e CA-09 interceptam HTTP/HTTPS no contexto de teste e recusam requisições externas. Não equivalem a uma auditoria completa de todo PDF ou site possível.
- CA-06 cobre texto selecionável, PDF sem camada de texto e rejeição de 1.001 páginas. O código também limita o arquivo a 100 MiB; esse limite de bytes não tem cenário próprio nesta suíte.
- CA-07 usa um adaptador de permissões somente no build de teste: verifica a origem solicitada e removida pela interface. A confirmação nativa, a revogação pelo navegador e a ativação automática real precisam de conferência manual em Edge/Brave.
- CA-08 verifica a seleção explícita do idioma e os títulos da ação. Detecção automática do idioma inicial do navegador não está comprovada por esse cenário.
- A suíte usa o build de teste com hosts sintéticos liberados. O ZIP experimental é gerado separadamente, com `MLA_TEST_MODE=false`, e precisa de inspeção própria do manifesto e instalação manual.
- O comando unitário não encontra testes e a cobertura não é medida, pois ainda não existem módulos em `src/domain/` e `src/application/`. A evidência executável atual está nos testes de navegador; não se declara cobertura de 80% do produto.

## Checklist documental do épico (DOC-01 a DOC-17)

| Item | Evidência / aplicabilidade |
| --- | --- |
| Regras e requisitos | [[Requisitos]], RN-0001 a RN-0004 e matriz acima |
| Arquitetura e contratos | [[docs-arquitetura-C4]], [[Referencias]]; OpenAPI e migrações não se aplicam: não há API, servidor ou banco |
| Decisão técnica | [[docs-decisoes-ADR-0001-stack]]; nenhuma tecnologia nova nesta tarefa |
| Design | [[DESIGN]] preservado; esta tarefa não altera a interface |
| Guia e runbooks | [[Uso-e-instalacao]] e [[Operacao]] |
| Dados e privacidade | [[Inventario-de-dados]] e [[Seguranca-e-privacidade]] |
| Glossário e memória | [[Glossario]] e [[Memoria]] |
| Histórico e changelog | [[Historico]] e [[CHANGELOG]]; conteúdo ainda não lançado fica em Não lançado |
| Comunidade | README com Wiki, Discussions, Project #33 e Releases; instruções de contribuição e segurança na raiz |
| Ícone e imagem social | Ícone da extensão em `public/`; upload do preview social continua pendente, conforme DESIGN |

## Conferência da candidata

Antes da publicação, baixar o ZIP identificado pela tag e SHA, verificar o SHA-256 e o SBOM, inspecionar `manifest.json`, instalar a pasta que contém esse manifesto e conferir os fluxos acima em navegador real. Somente esses bytes podem ser promovidos após homologação independente. Consulte [[Operacao]].

## Correção após teste no Edge

A primeira prova local foi reprovada pelo dono e originou a #26. O PR #28 foi revisado independentemente e mesclado em `07e79a9`, com CI verde e Wiki publicada. Oito regressões adicionais passaram para componentes, metadados, limite de caracteres e barra. O Edge 155 do Windows, em perfil isolado, abriu a matéria relatada com 15 parágrafos; PDF offline, tema e fechamento também foram conferidos no ZIP experimental. O novo teste do dono permanece pendente: não há candidata ou release de produção homologada. Consulte [[Correcao-26]].

## Tema automático e idioma inicial

A #30, PR #31, completa o tema **Auto** previsto no épico. A regressão `tests/regression/reader.spec.ts:#30 RN-0002` verifica mudança do sistema com o leitor aberto, prevalência do tema manual, persistência de `auto` após reabertura e layout em 360 px. Os nove aceites originais foram preservados.

A interface das preferências inicia em pt-BR e permite escolher en/es, conforme DESIGN. CA-08 verifica a seleção explícita; não se declara detecção automática do idioma do navegador.

## Reteste e complemento de layout #32

O dono confirmou a extração e reprovou o conjunto visual no novo reteste. A #32 corrige a organização da barra e do índice, acrescenta Centralizado e remove o teto de pixels no modo 100%. Quatro testes foram escritos antes da correção e falharam no código anterior; depois passaram os nove aceites originais e treze regressões (22 cenários). Testes anteriores preservados. Isso não é homologação humana do visual ou publicação. Evidência em [[docs-decisoes-ADR-0003-layout-leitura]].

## Complemento #34 e autorização dos testes

Nova interface cobre RN-0002 e RN-0005. Os nove critérios CA-01 a CA-09 permanecem; a alteração autorizada adapta a navegação aos botões Aa, ícones, listas e painel Mais. Oito cenários novos de #34, somados às treze regressões anteriores, verificam uma linha, expansão, estados, porcentagem, menu móvel, impressão, migração e foco. Rodadas devem ser sequenciais; não se declara cobertura unitária inexistente. Aceite visual e publicação ainda pendentes.

Validação oficial da #34: `npm run test:acceptance` aprovou os nove critérios CA-01 a CA-09 e as vinte e uma regressões, incluindo os oito cenários de barra adaptativa, no código `5c7c4dd`. As mudanças nos seletores de aceite foram autorizadas pelo dono: “pode arrumar os testes para as novas situações”. Não houve cenário pulado, limite ampliado ou asserção funcional removida.

## Complemento #36
Sete cenários novos falharam antes da implementação, com dois adicionais de controle local e rejeição de fonte remota. As regressões usam fontes realmente renderizadas (CDP), leitura automática de HTML/PDF, retorno ao original, restauração do scroll, temas e interface. Os nove aceites permanecem, com autorização de alteração registrada na #36: “pode arrumar os testes para as novas situações”. Ajustes preservam critérios e limites: cor Escuro, scroll da janela e origem exibida sem wildcard. O teste de impressão captura o estado da página antes de ativar o leitor, pois o body agora é ocultado durante a leitura.

Validação #36 no código a0c21dd: nove aceites e trinta regressões aprovados (39 cenários). Lint, tipos, arquitetura, bb verify e docs validate passaram. Edge 155 também confirmou as três famílias customizadas com glifos reais via CDP, os dois documentos locais, rolagem nativa e retorno ao PDF original.
