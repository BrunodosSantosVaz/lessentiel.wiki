# Operação e construção

## Desenvolvimento

Requisitos locais: Node.js 22.13 ou superior e npm 11. `npm ci` instala dependências fixadas no lockfile. `npm run dev` inicia WXT, `npm run build` compila o build de teste usado pelos testes de navegador, `npm run package:test` gera o ZIP universal de teste com a flag `leitor-avancado` ligada e `npm run package` gera o perfil normal, com a flag desligada.

## Privacidade operacional

A compilação não usa chaves nem envia conteúdo do usuário. O pacote de teste instala manualmente; permissões para ativação automática são concedidas pelo navegador, uma origem por vez. Um artefato para teste precisa ser conferido no navegador indicado pela candidata. A rc.2 foi homologada pelo dono; a flag de produção foi autorizada na preparação #52. Isso não substitui a publicação do pacote pelo fluxo protegido.

## Limitações conhecidas

PDFs acima de 100 MB são recusados; PDFs digitalizados sem camada de texto não têm OCR. Firefox, Safari, leitura em voz alta, conta, sincronização e backend estão fora do MVP.

## Testes da correção #26

`npm run test:acceptance` continua executando os nove cenários travados do épico #15 e, em seguida, `npm run test:regression`, com treze cenários adicionais: oito da #26, um de Auto #30 e quatro de layout #32. O comando de regressão também pode ser executado isoladamente após `npm run build`. Nenhum cenário existente em `tests/aceite/` foi alterado.

O primeiro commit de teste da branch substituta, `512aed2`, contém somente testes e reproduziu a perda do texto e as barras de 235 px no desktop e 621 px em 360 px de largura. A correção passou a extrair o artigo sintético em componentes e o texto já carregado da página pública relatada. Não se usa a página externa como dependência dos testes permanentes.

A compilação de teste libera hosts sintéticos e usa um adaptador de permissão: nunca distribua esse build como pacote de uso real. Gere o ZIP por `npm run package:test` e confira `host_permissions` contendo somente `file:///*` e ausência do adaptador `__mlaTestPermissions`. A homologação final depende do novo teste no Edge pelo dono, conforme [[Correcao-26]].

## Release e recuperação

O fluxo padrão corta uma branch `release/x.y.z` da `develop`, gera candidata `vX.Y.Z-rc.N` com checksums, SBOM e procedência, pede homologação independente dos mesmos bytes e só então promove. A Wiki precisa ter `CHANGELOG.md` lógico com a seção da versão e publicação confirmada. O `gate` e o ambiente `production` continuam obrigatórios. A janela do contrato é 12:00–21:00 UTC; ativar a flag é uma decisão do dono.

O código atual resolve a flag na compilação por `MLA_FEATURE_READER`/`MLA_TEST_MODE`; alterar somente `flags.toml` não muda o ZIP. Por isso é necessário conferir se o perfil da candidata contém o comportamento que será homologado. O build de teste automático não deve ser promovido como ZIP de uso real.

Para voltar um teste local, desative a extensão, extraia o ZIP anterior verificado em outra pasta e carregue essa pasta. A primeira versão não tem pacote de produção anterior para rollback. Não apague nem mova tags; uma correção publicada exige nova versão. Remover a extensão pode apagar suas preferências e sites locais.

## Backup, restauração e incidentes

Não há banco remoto, documentos armazenados, backup de servidor ou rotina de migração. Não há exportação/restauração de preferências implementada. O usuário mantém seus PDFs originais e pode reinstalar um ZIP verificado; as opções locais podem ser configuradas novamente. Consulte [[Inventario-de-dados]].

Se houver comportamento inesperado, desative a extensão e remova seus sites automáticos/permissões. Registre versão, SHA-256 e passos com conteúdo sintético. Não publique páginas, PDFs pessoais ou segredos em issues. Use o canal privado descrito em `SECURITY.md` para vulnerabilidades. Não há segredo de execução no produto para rotacionar; credenciais de manutenção da esteira ficam no GitHub e, se comprometidas, devem ser revogadas pelo responsável.

## Reteste do layout #32

Em perfil isolado, conferir barra clara/escura com Georgia, abrir Índice e confirmar coluna à esquerda sem alterar a altura do cabeçalho. Selecionar Centralizado, levar largura a 100%, redimensionar/reabrir e conferir persistência. Em 360 px, conferir ausência de rolagem horizontal, painel dentro da janela e Escape recolhendo o índice antes de fechar o leitor. O relato do dono confirmou a extração, mas ainda não homologou o novo layout.

## Conferência da barra adaptativa #34

Validar1920/1440/1280/1024/768/360px e retorno à largura inicial: uma linha, nenhum controle perdido e nenhum scroll horizontal. Conferir mouse, Enter/Espaço, Escape, foco ao recolher, preferências antigas, valores percentuais e impressão sem elementos da origem. O runner passa a ter vinte regressões; os nove aceites foram adaptados com autorização explícita do dono. Não distribuir o build de testes; gerar package:test e inspecionar o ZIP real.

## Pacote e regressões #36
O ZIP de teste mantém leitura ligada e testMode desligado; host_permissions deve conter somente file:///*, nunca HTTP/HTTPS globais. Build normal com flag desligada continua sem host local. Testar acesso file:// ligado/desligado, automação desligada com ativação manual, PDF retornando ao original sem ciclo e fonte realmente renderizada via CDP. Não usar screenshots de documentos privados nas evidências. As quatro opções de fonte existentes são distintas após corrigir o carregamento.

## #40 — Nome e homologação
Repositório oficial: https://github.com/BrunodosSantosVaz/lessentiel. O quadro mantém o número 33 e seus 15 estados; apenas o título foi atualizado. A candidata é cortada de develop por bb release cut, compilada pelo workflow Candidate e publicada como prerelease imutável v0.1.0-rc.N. Seus assets incluem ZIP, checksums, SBOM e procedência quando suportada. O ZIP a testar é o asset da candidata; não recompilar depois de sua verificação. Não aprovar production nesta etapa. A página do GitHub poderá exibir develop durante homologação para mostrar o README e os ícones atuais, mantendo main como branch protegida de produção; restaurar main como padrão antes da publicação estável.

## Primeira publicação — preparação17/10/2026
Rc.2 aprovada pelo dono. Regularizar #49 pela manutenção do plano de controle, registrar checklist/auditoria e flags na release e gerar candidata coerente. [[Bootstrap-producao]]; [[Auditoria-2026-10-17]]. Respeitar janela12–21UTC; nunca aprovar production por API. Aguardando execução dos portões, sem produção concluída.

## Preparação #52
PR50 integrado à main. Inventário completo, checklist de produção e flag autorizada reunidos na release; próxima candidata rc.3. As variáveis MLA_FEATURE_READER, MLA_TEST_MODE e BB_RC controlam apenas a compilação; não há variáveis ou chaves para o usuário instalado. Conferir ausência de adaptador sintético no ZIP. A rc.3 não altera o código funcional da rc.2 aprovada. A publicação estável ainda não foi concluída.

## Janela autorizada em 17/10/2026
O dono autorizou explicitamente publicar agora após o bloqueio horário da simulação39000293699. A janela vigente passa a03:00–21:00UTC (00h–18h de Brasília); horários12–21UTC descritos acima são históricos. Mudança limitada ao contrato, com ADR-0011, revisão e sincronização formal. A aprovação humana do ambiente production permanece obrigatória. [[docs-decisoes-ADR-0011-janela-publicacao]].

## Produção 0.1.0 — 17/10/2026
Publish 39001345753 concluiu com sucesso após confirmação humana. PR 46 integrado à main 4f69e2025992e8be9421ac605855985cee0ea0f4, tag imutável v0.1.0, épico #15 em Done e milestone fechado. ZIP de 896998 bytes, SHA-256 b21d2213f2224e6d54d57e636e2fbf55a779c1751943bccda030cb0b65476705, idêntico à rc.4. Sem recompilação na promoção. A janela vigente é 03:00–21:00UTC.

Após o primeiro tag estável, DOC-17 exige literalmente docs/design/icone.svg, mesmo em repositório público com identidade funcional em assets/brand e public/icons. A manutenção registra nesse caminho o mesmo SVG aprovado e o declara arquivo funcional; não alterar framework nem desligar o check. O retorno à develop leva somente testes já aprovados e exige o recibo da decisão original, sem modificar seu conteúdo.

## #60 — Metadados de versão
BB_RC identifica a etapa da esteira e não altera a versão mostrada na extensão. Manifest.version_name acompanha package.json para permitir a promoção dos mesmos bytes sem exibir uma prévia no navegador. Patch preparado: 0.1.1. Cortar a release com a versão já registrada e o changelog revisado; não substituir assets ou tags de 0.1.0. [[Correcao-versao-60]].
