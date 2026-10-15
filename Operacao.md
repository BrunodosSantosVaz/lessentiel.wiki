# Operação e construção

## Desenvolvimento

Requisitos locais: Node.js 22.13 ou superior e npm 11. `npm ci` instala dependências fixadas no lockfile. `npm run dev` inicia WXT, `npm run build` compila o build de teste usado pelos testes de navegador, `npm run package:test` gera o ZIP universal de teste com a flag `leitor-avancado` ligada e `npm run package` gera o perfil normal, com a flag desligada.

## Privacidade operacional

A compilação não usa chaves nem envia conteúdo do usuário. O pacote de teste instala manualmente; permissões para ativação automática são concedidas pelo navegador, uma origem por vez. Um artefato para teste precisa ser conferido no navegador indicado pela candidata. Produção permanece desligada até homologação.

## Limitações conhecidas

PDFs acima de 100 MiB ou 1.000 páginas são recusados; PDFs digitalizados sem camada de texto não têm OCR. Firefox, Safari, leitura em voz alta, conta, sincronização e backend estão fora do MVP. A suíte atual é descrita em [[Aceite-do-MVP]]; unitários e cobertura de domínio/aplicação ainda não existem.

## Compilação e conferência do ZIP

Após `npm ci`, execute os comandos de tipos, lint, arquitetura e `bb test --base develop`. Para teste local, use `npm run package:test`. Inspecione o ZIP: `manifest.json` na raiz, Manifest V3, `host_permissions` vazio, permissões opcionais de HTTP/HTTPS, fontes WOFF2 e worker PDF.js presentes. O código do adaptador `__mlaTestPermissions` não deve aparecer no JavaScript distribuído. Registre o SHA do código e calcule SHA-256 do ZIP; uma nova compilação é um artefato novo até a identidade dos bytes ser verificada.

## Release e recuperação

O fluxo padrão corta uma branch `release/x.y.z` da `develop`, gera candidata `vX.Y.Z-rc.N` com checksums, SBOM e procedência, pede homologação independente dos mesmos bytes e só então promove. A Wiki precisa ter `CHANGELOG.md` lógico com a seção da versão e publicação confirmada. O `gate` e o ambiente `production` continuam obrigatórios. A janela do contrato é 12:00–21:00 UTC; ativar a flag é uma decisão do dono.

O código atual resolve a flag na compilação por `MLA_FEATURE_READER`/`MLA_TEST_MODE`; alterar somente `flags.toml` não muda o ZIP. Por isso é necessário conferir se o perfil da candidata contém o comportamento que será homologado. O build de teste automático não deve ser promovido como ZIP de uso real.

Para voltar um teste local, desative a extensão, extraia o ZIP anterior verificado em outra pasta e carregue essa pasta. A primeira versão não tem pacote de produção anterior para rollback. Não apague nem mova tags; uma correção publicada exige nova versão. Remover a extensão pode apagar suas preferências e sites locais.

## Backup, restauração e incidentes

Não há banco remoto, documentos armazenados, backup de servidor ou rotina de migração. Não há exportação/restauração de preferências implementada. O usuário mantém seus PDFs originais e pode reinstalar um ZIP verificado; as opções locais podem ser configuradas novamente. Consulte [[Inventario-de-dados]].

Se houver comportamento inesperado, desative a extensão e remova seus sites automáticos/permissões. Registre versão, SHA-256 e passos com conteúdo sintético. Não publique páginas, PDFs pessoais ou segredos em issues. Use o canal privado descrito em `SECURITY.md` para vulnerabilidades. Não há segredo de execução no produto para rotacionar; credenciais de manutenção da esteira ficam no GitHub e, se comprometidas, devem ser revogadas pelo responsável.
