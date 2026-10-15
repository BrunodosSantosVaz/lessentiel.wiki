# Operação e construção

## Desenvolvimento

Requisitos locais: Node.js 22.13 ou superior e npm 11. `npm ci` instala dependências fixadas no lockfile. `npm run dev` inicia WXT; `npm run build` compila a extensão; `npm run package` gera um ZIP universal.

## Privacidade operacional

A compilação não usa chaves nem envia conteúdo do usuário. O perfil compilado não publica automaticamente em lojas. Um artefato para teste precisa ser instalado manualmente e conferido no navegador indicado pela candidata.

## Limitações conhecidas

PDF escaneado sem camada de texto não tem OCR. Firefox, Safari, leitura em voz alta, conta, sincronização e backend estão fora do MVP.
