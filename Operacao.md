# Operação e construção

## Desenvolvimento

Requisitos locais: Node.js 22.13 ou superior e npm 11. `npm ci` instala dependências fixadas no lockfile. `npm run dev` inicia WXT, `npm run build` compila o build de teste usado pelos testes de navegador, `npm run package:test` gera o ZIP universal de teste com a flag `leitor-avancado` ligada e `npm run package` gera o perfil normal, com a flag desligada.

## Privacidade operacional

A compilação não usa chaves nem envia conteúdo do usuário. O pacote de teste instala manualmente; permissões para ativação automática são concedidas pelo navegador, uma origem por vez. Um artefato para teste precisa ser conferido no navegador indicado pela candidata. Produção permanece desligada até homologação.

## Limitações conhecidas

PDFs acima de 100 MB são recusados; PDFs digitalizados sem camada de texto não têm OCR. Firefox, Safari, leitura em voz alta, conta, sincronização e backend estão fora do MVP.

## Testes da correção #26

`npm run test:acceptance` continua executando os nove cenários travados do épico #15 e, em seguida, `npm run test:regression`, com nove cenários adicionais: oito da correção de componentes/barra #26 e um de tema automático #30. O comando de regressão também pode ser executado isoladamente após `npm run build`. Nenhum cenário existente em `tests/aceite/` foi alterado.

O primeiro commit de teste da branch substituta, `512aed2`, contém somente testes e reproduziu a perda do texto e as barras de 235 px no desktop e 621 px em 360 px de largura. A correção passou a extrair o artigo sintético em componentes e o texto já carregado da página pública relatada. Não se usa a página externa como dependência dos testes permanentes.

A compilação de teste libera hosts sintéticos e usa um adaptador de permissão: nunca distribua esse build como pacote de uso real. Gere o ZIP por `npm run package:test` e confira `host_permissions` vazio e ausência do adaptador `__mlaTestPermissions`. A homologação final depende do novo teste no Edge pelo dono, conforme [[Correcao-26]].
