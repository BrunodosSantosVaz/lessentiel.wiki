# Memória de execução

## 15/10/2026 — correção #26

- Repositório público: resolver documentação pelo manifesto e pela Wiki. A proposta da #21 estava preparada quando o dono reprovou o pacote; preservar sua branch para consolidação posterior, sem publicá-la como se a homologação tivesse passado.
- O MSN do relato coloca o corpo em `CP-ARTICLE` com Shadow DOM aberto. `cloneNode` do documento não copia esse conteúdo. A correção monta uma árvore composta inerte e a sanitização continua obrigatória.
- Não copiar a referência HTML privada do dono para Git ou Wiki. A direção visual solicitada foi barra plana, agrupada e compacta.
- No Playwright, usar `channel: chromium` para extensões em headless. O shell headless padrão pode não carregar o service worker; isso não significa falha do ZIP.
- `npm run build` é build de testes; `npm run package:test` habilita o leitor sem o adaptador de testes. O perfil normal usa o recurso desligado. Não distribuir o diretório gerado pelo runner como pacote para o dono.
- O contrato mantém a flag sob decisão do dono, e a primeira release está bloqueada pela #26 até novo teste no Edge. Não inventar homologação nem encerrar o bloqueio só porque o Chromium automatizado passou.

- A primeira tentativa de PR #27 foi reprovada: a CI só aceita caminhos de teste no primeiro commit e a revisão achou perda de metadados do head. O histórico anterior foi preservado; na branch substituta, `512aed2` é somente testes e `f8b588a` contém a correção/configuração. Preservar title/author/JSON-LD inertes ao mudar a extração.

## Consolidação documental de 15/10/2026
- O repositório é público: documentos de sistema ficam exclusivamente nesta Wiki. `.bigbang-docs.json` fixa base, proposta, fontes e hashes; usar `bb docs read` para resolver nomes lógicos.
- Os PRs #22 a #25 entregaram os testes e implementações do épico #15. A #17 duplicava a suíte da #16 e foi cancelada depois da execução dos nove critérios já existentes. A documentação final é a #21.
- O PR #25 apontava para a proposta `fab03c7`, mas a Wiki oficial ainda estava em `d96e5c5`. A proposta aprovada foi publicada por fast-forward e validada antes da consolidação.
- Branches de tarefas podem ter sido criadas antes das implementações. Depois do claim, conferir a base e atualizar por fast-forward da `develop` antes de editar; não reintroduzir marcas de teste pendente de uma branch antiga.
- `npm run build` é build de testes e libera hosts sintéticos. `npm run package:test` habilita o leitor sem o adaptador de testes; `npm run package` mantém o leitor desligado. Não distribuir `.output/chrome-mv3` após testes como se fosse o pacote experimental verificado.
- A flag do manifesto está desligada em produção; a configuração WXT atual deriva a constante de variáveis de build e não lê `flags.toml`. Antes de prometer ativação em produção, conferir a ligação entre esses dois mecanismos.
- A suíte tem nove aceites e nove regressões de navegador; `npm test` não encontra unitários e a cobertura não mede módulos inexistentes de domínio/aplicação. Não reportar isso como cobertura de 80% do código.
- CA-07 substitui as chamadas de permissão na interface apenas em modo de teste; o consentimento nativo e a ativação automática real precisam de conferência em navegador real.
- Se houver falha de DNS no ambiente de execução, aguardar o fim da instalação antes de repeti-la com rede permitida. Instalações simultâneas no mesmo `node_modules` podem deixar dependências incompletas.
- A conta proprietária autenticada é necessária para `bb autonomy check` inspecionar os controles de bypass dos rulesets. Não enfraquecer os controles para fazer o comando passar.
- A janela contratual de publicação é 12:00–21:00 UTC. O ambiente `production` mantém sua aprovação humana. Preview social exige upload pela interface do GitHub e segue pendente.
- A #30 completa Auto, previsto no escopo do épico. Preferência local salva `auto`; a cor resolvida acompanha o sistema só nesse modo. Não sobrescrever a escolha por light/dark ao mudar o sistema. Remover o listener ao fechar. O teste específico está no runner de regressão, fora de tests/aceite.

- PR #31 integrado: tema Auto acompanha o sistema e tem teste próprio. A consolidação #21 preserva essa documentação. A #26 segue em QA humano e bloqueia produção; teste automatizado não remove esse bloqueio.
- Controller antigo de push falhou ao ler ProjectV2 número 0 da main anterior à aplicação; o Controller do evento pull_request lê a configuração atual e passou. Não desabilitar checks; conferir a configuração ao preparar a primeira release.

## Reteste #32

O dono confirmou texto, mas não aprovou visual; #26 continua bloqueando publicação. Correção complementar #32: não recolocar o índice dentro do header, não limitar `full` a 1000px e preservar `center` ao carregar preferências. Modelo privado usado apenas para direção visual. CA-03 exige raio14px e consulta botão Índice por nome parcial; o botão secundário se chama Recolher navegação para evitar ambiguidade, sem alterar teste protegido. Georgia é fonte nativa opcional com fallback; fontes WOFF2 continuam incluídas.

## Barra adaptativa #34

O dono autorizou explicitamente adaptar os aceites: “pode arrumar os testes para as novas situações”. Antes disso a proposta foi validada fora de tests/aceite. Preservar os nove critérios e não confundir adaptação de seletores com retirada de cobertura. Não rodar dois Playwright gravando no mesmo outputDir; houve colisão de artefatos numa rodada local e a validação foi repetida sequencialmente. A barra mede espaço real, mantém os nós e move ajustes para Mais; não recolocar wrap. O modo percentual migra valores antigos. Impressão oculta temporariamente o body original e restaura valor/prioridade de display, sem depender de CSS global da origem.

Na revisão #35, restaurar tabindex=0 nos botões movidos ao painel de formulário: o roving tabindex da linha não pode ser herdado ali. O oitavo teste #34 reproduziu a falha antes da correção. ResizeObserver aplica a adaptação em rAF: a asserção de largura do teste #32 deve aguardar o recálculo com expect.poll, sem ampliar limites. RN-0005 é citada no CA-03 e nos oito regressivos específicos.

## #36 — fontes e arquivos locais
@font-face no Shadow DOM não provava uso das fontes no Chromium. Registrar FontFace binário no document.fonts com prefixo MLA e remover ao fechar; validar glifos com CDP CSS.getPlatformFontsForNode. file:// precisa de host permitido e do opt-in nativo do navegador. PDF viewer interno não aceita a injeção comum: redirecionar PDF local à página própria, validar file/sufixo/limites e registrar bypass transitório na volta para não entrar em ciclo. UI automática pode ser desligada; manual permanece. Troca para scroll nativo exige atualizar testes que chamavam veil.scrollTo. Estilos e posição originais devem voltar. Não publicar os documentos fornecidos; capturas só sintéticas.

## 16/10/2026 — reteste #38
O primeiro ZIP da sessão foi gerado de develop local desatualizada (4c70986); origin/develop correto era 45e2482. Sempre buscar e conferir o SHA antes de empacotar. O .git do checkout original estava somente leitura: correção em clone temporário e worktree próprio, com posse bb confirmada. Não confundir npm run build (adaptador de testes) com package:test (experimental para o dono). Chromium local falhou antes de abrir por setsockopt não permitido; usar evidência de CI, sem declarar que erro ambiental reproduz bug funcional. Setas exclusivas do modo compacto; fonte segmentada e índice aninhado. Imagens sem src até opt-in; conservar a sanitização e o bloqueio de publicidade identificável.

CA-06 antigo exigia seta desktop; decisão approved:test-change registrada por bb no bug38 e PR39 com a autorização persistente do dono. Agora aciona Sépia por helper e confere data-theme, preservando PDF/limites. CI do SHA29f9030 aprovou 9 aceites e 36 regressões, inclusive popup nativo via CDP; o evento Playwright page não representa o alvo nativo do popup. Rules pode executar antes de um label recém-registrado: repetir apenas o job após o recibo, nunca adicionar label legada para contornar.

## 16/10/2026 — rebranding #40
Dono forneceu lessentiel-icon e definiu L’Essentiel; repositório renomeado para lessentiel, preservando IDs/issues/Project33. Atualizar origin e manifesto antes de usar bb; GitHub mantém redirecionamentos antigos. Arquivos funcionais: public/icons/{light,dark}; fontes de marca em assets/brand. Não renomear chaves readerPreferences ou identificadores internos/data-leitor-limpo-host/MLA de fontes: não são marca exibida e sua estabilidade preserva compatibilidade/testes. CA-08/09 tiveram somente strings de nome atualizadas com autorização registrada; os nove critérios continuam. O checkout original mla/ tem .git somente leitura nesta sessão e o pai Projetos não é gravável; sua renomeação não pode ser alegada como concluída daqui. Usar pacote oficial da candidata e helper local seguro de renomeação/atualização fora da sessão restrita. Durante homologação a apresentação pública pode usar develop; antes de publicação estável, voltar default branch para main.

A primeira CI de #40 detectou título de Sobre ambíguo com o nome da aplicação; corrigido para “Sobre o sistema”, preservando o teste de aceite. A renomeação do repositório deve ser concluída após o merge da configuração: o job de regras lê a branch base e o endpoint antigo devolve HTTP 307 em mutações. O nome remoto anterior foi restaurado temporariamente para executar o portão sem desvios.

A regressão do popup nativo detectou arredondamento de um pixel após a tipografia da marca. Alturas de linha do popup passaram a usar pixels inteiros; o teste rigoroso de área útil/botões foi preservado. A branch padrão foi ajustada para develop durante a integração para que o controlador use o Project33 configurado, pois a main ainda contém somente a Fundação com Project0. Restaurar main antes da publicação estável.

O corte0.1.0 gerou manifesto documental com arrays expandidos, reprovado pelo formatter existente. A tarefa documental#42 normaliza os metadados pela develop e sincroniza para a release sem editar framework ou enfraquecer checks. A primeira execução da candidata foi interrompida antes de publicar. A proposta de changelog foi revisada para pt-BR e para conservar somente um bloco de mudanças não lançadas.

## 16/10/2026 — documentos #47
O bug de artigo foi reproduzido com HTML fictício: Readability retornava article de cabeçalho vazio e parágrafos irmãos; extrair somente o innerHTML do primeiro article descartava o corpo. Desembrulhar todos os article sanitizados preserva irmãos e evita regiões de artigo aninhadas. A URL exata do G1 não foi acessível; não alegar validação ao vivo nem copiar matéria para fixture.

PDF agora é manual por pedido explícito do dono. Não reintroduzir redirecionamento no onUpdated nem o bypass de retorno, agora desnecessário. Reconhecer a própria pdf.html com source local para alternar de volta; URL.origin de chrome-extension não deve ser usada para compor o endereço: validar protocolo, host e caminho. HTML local continua automático por preferência existente. PDF texto é geometria: reconstruir linhas antes da ordem de colunas; evitar juntar esquerda/direita como uma frase. O helper pdf-text é puro; testes adicionais rodam sem navegador. Layout complexo permanece heurístico e OCR não faz parte do produto.

Commit de testes 031154c, CI38856759795: nove aceites e 37 regressões passaram; três cenários #47 falharam pelo comportamento esperado antes da correção. O Chromium local continua indisponível pela restrição de setsockopt; usar CI do SHA final, sem converter erro ambiental em reprodução funcional. Nova candidata deve ser rc.2, sem mover rc.1. Manter mesma pasta local da instalação ao atualizar para conservar identidade/preferências.

O portão de rastreabilidade exige citação de RN vigente em tests/aceite, não somente regressões. A #47 acrescenta CA-10 em arquivo novo; não alterar linhas dos nove aceites existentes.

A revisão independente encontrou colunas com baselines deslocadas: não exigir pares na mesma altura. Detectar texto dos dois lados com gutter claro. O caso puro adicional conserva ordem mesmo com diferença vertical de 8 unidades. CA-10 foi acrescentado em arquivo próprio; nove aceites existentes intactos. Validação de retorno cobre origem/caminho e igualdade com source; rejeição responde false sem navegar.

## 17/10/2026 — preparação de produção
Dono aprovou rc.2 e produção. Main ainda era Fundação inicial, sem aplicação/package/contrato, com workflows bb-framework e perfil deploy. Regularizar via manutenção operacional, não merge manual de release. comando.sh adia comandos somente pela regra nativa de nenhum artefato presente; conservar comandos/scanners. Inventário da manutenção cobre plano de controle; o manifesto da aplicação fica na release. Scanners CodeQL analisar verde não significava agregado verde: alertas1/2 são asserções de teste, confirmadas como falso positivo por revisão independente (ADR-0010). Sem mudar testes ou scanner. Janelaautonomia12–21UTC e aprovação ambienteproduction continuam. RC2 precisa continuar imutável; mudanças de checklist/flags/manifesto exigem candidata nova pelo gate deSHA.

A main inicial ainda guardava o plano original na raiz pública. A manutenção preserva seu conteúdo integral em Plano-original na Wiki antes de remover somente a cópia rastreada da main; o arquivo pessoal do checkout original não é alterado.

Na manutenção sem aplicação, CodeQL detectou JavaScript pela stack do repositório, mas o checkout inicial só tinha Python/framework e metadados. Os dois testes operacionais foram portados de unittest para node:test da stack do projeto, com as mesmas asserções e sem dependências, para manter um teste real e analisável de JavaScript nesse plano de controle. Não adicionar código fictício nem desligar scanner para satisfazer a detecção.

## Integração #52
PR50 publicou os controles na main c3b6fdf. A junção à aplicação conflitou somente no README/manifesto: preservar o inventário completo da aplicação e incorporar RF-0003, nunca substituí-lo pelo inventário reduzido da manutenção. Código funcional idêntico à rc.2; mudança em flags/checklist/Wiki exige rc.3 pelo gate de SHA. O dono autorizou flag e produção; janela e ambiente protegido continuam obrigatórios.

## Janela autorizada em 17/10/2026
O dono autorizou explicitamente publicar agora após o bloqueio horário da simulação39000293699. A janela vigente passa a03:00–21:00UTC (00h–18h de Brasília); horários12–21UTC descritos acima são históricos. Mudança limitada ao contrato, com ADR-0011, revisão e sincronização formal. A aprovação humana do ambiente production permanece obrigatória. [[docs-decisoes-ADR-0011-janela-publicacao]].

## Primeira produção confirmada — 17/10/2026
Publish 39001345753SUCCESS após aprovação humana; versão 0.1.0 / merge 4f69e20. Fonte da candidata a89d340, Wiki da entrega efd8b788, ZIP da rc.4 promovido sem rebuild e sem mudança de hash. Atenção: has_release ativa DOC-17 somente após o primeiro tag estável; manter cópia funcional idêntica da marca em docs/design/icone.svg e exceção registrada no manifesto. A regra não aceita apenas os ícones já presentes em assets/brand/public. O retorno main→develop pode exigir PR mesmo com ancestralidade; a proteção do novo CA-10 requer recibo da aprovação original do dono, nunca alteração ou enfraquecimento dos testes.

## #60 — Não gravar rc no campo de exibição
Publish compilado promove os mesmos bytes: BB_RC no version_name sobrevive à publicação estável. Campo deve seguir a versão do pacote, sem sufixo; a prévia é identificada no tag/ZIP. Teste unitário com BB_RC=4 falhou em 4af48ce antes da correção. A regressão Sobre usa manifest.version e igualdade exata, preservando a validade em patches futuros. Nenhum aceite protegido foi alterado.
