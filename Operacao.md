# Operação e construção

## Desenvolvimento

Requisitos locais: Node.js 22.13 ou superior e npm 11. `npm ci` instala dependências fixadas no lockfile. `npm run dev` inicia WXT, `npm run build` compila o build de teste usado pelos testes de navegador, `npm run package:test` gera o ZIP universal de teste com a flag `leitor-avancado` ligada e `npm run package` gera o perfil normal, com a flag desligada.

## Privacidade operacional

A compilação não usa chaves nem envia conteúdo do usuário. O pacote de teste instala manualmente; permissões para ativação automática são concedidas pelo navegador, uma origem por vez. Um artefato para teste precisa ser conferido no navegador indicado pela candidata. Produção permanece desligada até homologação.

## Limitações conhecidas

PDFs acima de 100 MB são recusados; PDFs digitalizados sem camada de texto não têm OCR. Firefox, Safari, leitura em voz alta, conta, sincronização e backend estão fora do MVP.
