# Memória de execução

## 15/10/2026 — consolidação do MVP (#21)

- O repositório é público: documentos de sistema ficam exclusivamente nesta Wiki. `.bigbang-docs.json` fixa base, proposta, fontes e hashes; usar `bb docs read` para resolver nomes lógicos.
- Os PRs #22 a #25 entregaram os testes e implementações do épico #15. A #17 duplicava a suíte da #16 e foi cancelada depois da execução dos nove critérios já existentes. A documentação final é a #21.
- O PR #25 apontava para a proposta `fab03c7`, mas a Wiki oficial ainda estava em `d96e5c5`. A proposta aprovada foi publicada por fast-forward e validada antes da consolidação.
- Branches de tarefas podem ter sido criadas antes das implementações. Depois do claim, conferir a base e atualizar por fast-forward da `develop` antes de editar; não reintroduzir marcas de teste pendente de uma branch antiga.
- `npm run build` é build de testes e libera hosts sintéticos. `npm run package:test` habilita o leitor sem o adaptador de testes; `npm run package` mantém o leitor desligado. Não distribuir `.output/chrome-mv3` após testes como se fosse o pacote experimental verificado.
- A flag do manifesto está desligada em produção; a configuração WXT atual deriva a constante de variáveis de build e não lê `flags.toml`. Antes de prometer ativação em produção, conferir a ligação entre esses dois mecanismos.
- A suíte tem nove cenários de navegador; `npm test` não encontra unitários e a cobertura não mede módulos inexistentes de domínio/aplicação. Não reportar isso como cobertura de 80% do código.
- CA-07 substitui as chamadas de permissão na interface apenas em modo de teste; o consentimento nativo e a ativação automática real precisam de conferência em navegador real.
- Se houver falha de DNS no ambiente de execução, aguardar o fim da instalação antes de repeti-la com rede permitida. Instalações simultâneas no mesmo `node_modules` podem deixar dependências incompletas.
- A conta proprietária autenticada é necessária para `bb autonomy check` inspecionar os controles de bypass dos rulesets. Não enfraquecer os controles para fazer o comando passar.
- A janela contratual de publicação é 12:00–21:00 UTC. O ambiente `production` mantém sua aprovação humana. Preview social exige upload pela interface do GitHub e segue pendente.
