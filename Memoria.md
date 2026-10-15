# Memória de execução

## 15/10/2026 — correção #26

- Repositório público: resolver documentação pelo manifesto e pela Wiki. A proposta da #21 estava preparada quando o dono reprovou o pacote; preservar sua branch para consolidação posterior, sem publicá-la como se a homologação tivesse passado.
- O MSN do relato coloca o corpo em `CP-ARTICLE` com Shadow DOM aberto. `cloneNode` do documento não copia esse conteúdo. A correção monta uma árvore composta inerte e a sanitização continua obrigatória.
- Não copiar a referência HTML privada do dono para Git ou Wiki. A direção visual solicitada foi barra plana, agrupada e compacta.
- No Playwright, usar `channel: chromium` para extensões em headless. O shell headless padrão pode não carregar o service worker; isso não significa falha do ZIP.
- `npm run build` é build de testes; `npm run package:test` habilita o leitor sem o adaptador de testes. O perfil normal usa o recurso desligado. Não distribuir o diretório gerado pelo runner como pacote para o dono.
- O contrato mantém a flag sob decisão do dono, e a primeira release está bloqueada pela #26 até novo teste no Edge. Não inventar homologação nem encerrar o bloqueio só porque o Chromium automatizado passou.

- A primeira tentativa de PR #27 foi reprovada: a CI só aceita caminhos de teste no primeiro commit e a revisão achou perda de metadados do head. O histórico anterior foi preservado; na branch substituta, `512aed2` é somente testes e `f8b588a` contém a correção/configuração. Preservar title/author/JSON-LD inertes ao mudar a extração.

- A #30 completa Auto, previsto no escopo do épico. Preferência local salva `auto`; a cor resolvida acompanha o sistema só nesse modo. Não sobrescrever a escolha por light/dark ao mudar o sistema. Remover o listener ao fechar. O teste específico está no runner de regressão, fora de tests/aceite.
