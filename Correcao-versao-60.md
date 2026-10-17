# Correção #60 — Versão exibida na extensão

## Finalidade e atores
O usuário identifica a versão estável instalada pelo navegador e por Sobre o sistema.

## Reprodução
O ZIP oficial 0.1.0 tinha version=0.1.0 e version_name=0.1.0-rc.4. O Candidate definia BB_RC e a configuração acrescentava o sufixo ao manifesto. Publish promove os mesmos bytes, portanto o sufixo também aparecia na instalação estável.

## Correção
A versão exibida segue package.json, inclusive no build candidato. A identificação da prévia permanece no tag e no nome do ZIP no GitHub. A versão 0.1.1 é um patch; não substituir o ZIP ou mover o tag 0.1.0.

## Fluxo e validações
Instalar o ZIP estável e abrir Sobre: versão exibida igual à versão numérica do manifesto, sem rc. O teste unitário importa a configuração real com BB_RC=4, reproduzindo a falha antes da correção. A regressão de interface exige igualdade exata com manifest.version, em vez de substring fixa 0.1.0, mantendo os demais controles e persistência. Aceites protegidos não foram alterados.

## Permissões e erros
Sem alteração de permissões, extração, armazenamento, temas, PDF ou dependências. A promoção continua sem recompilação. Se a candidata divergir do SHA revisado ou os checks falharem, não publicar.

## Resultado
Pacote preparado 0.1.1 com identificação estável, preservando as versões anteriores e a rastreabilidade. A publicação depende de CI, QA técnica independente e confirmação humana do ambiente production.
