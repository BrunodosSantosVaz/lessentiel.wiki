# ADR-0010 — Classificação dos alertas CodeQL em asserções

Estado: proposto para revisão; dispensa somente após confirmação independente documentada.

## Evidência
CodeQL js/incomplete-url-scheme-check: alerta1 em tests/aceite/15-leitor-limpo/reader.spec.ts:177 e alerta2 em tests/regression/reader.spec.ts:167, observados no check116835631471 do PR46. O código conta/asserta ausência de links javascript: durante testes Playwright; essas expressões não autorizam href nem sanitizam o produto.

A revisão independente /root/review_production_46 confirmou DOMPurify3.4.17 obrigatório em src/platform/extract-article.ts:134, sem ALLOW_UNKNOWN_PROTOCOLS ou ALLOWED_URI_REGEXP personalizados. A biblioteca possui whitelist de protocolos e desconhecidos desligados. As imagens têm whitelist HTTP/HTTPS em extract-article.ts:24 e src/srcset são retirados antes de renderizar. Não foi demonstrado fluxo explorável por essas asserções.

## Decisão e limites
Classificar somente esses dois alertas como falso positivo, com justificativa auditável no GitHub. Não editar aceites, não adicionar supressão global, não desligar scanner ou liberar protocolos no runtime. Futuro alerta em código de execução exige nova avaliação. O registro em [[Excecoes-de-padroes]] documenta a classificação, sem dispensar SEG-IA ou alterar o padrão.
