# RF-0003 — Controles para a primeira produção

## Finalidade
Regularizar os controles da main antes de promover a aplicação já existente na release, sem incorporar ou publicar seu artefato pela manutenção.

## Atores
Dono do projeto, agente com posse e revisor independente, usando GitHub Actions e o quadro público.

## Pré-condições
A main ainda contém somente a Fundação inicial d03090d; a aplicação está na release/0.1.0, candidata rc.2. O dono aprovou a candidata e pediu produção em 17/10/2026.

## Fluxo principal
A manutenção #49 parte da main, restaura a configuração compiled/lessentiel/Project33 já aprovada na release e leva exatamente o contrato de autonomia existente para a branch de destino. Não amplia alvos, riscos, portões, janela ou validade. bb generate --pipeline substitui os workflows do framework copiado inicialmente pelos workflows do projeto; bb verify confirma a camada gerada. O contrato .bigbang-producao.json explicita verificações aplicáveis à extensão local. A manutenção entra pelo Publish maintenance, com revisão e gate; a aplicação só entra pelo Publish da release.

## Validações
tests/operacao/bootstrap.test.mjs verifica a correspondência entre origin canônico e o endereço usado pela CLI e valida os controles gerados. Antes da correção, a asserção do repositório falha na main: mla versus lessentiel. Depois, os dois casos passam. bb verify passa. Nenhum caminho configurado do artefato existe nesta manutenção: comando.sh aplica a regra nativa de Fundação e adia npm/build até a aplicação entrar pela release; os comandos foram conservados integralmente, sem esvaziar ou enfraquecer CI. Testes do produto continuam obrigatórios na candidata completa.

## Alternativas e erros
HTTP307 em mutações pelo nome antigo reproduzido na CI do PR 46. Adotar o nome antigo como solução permanente ou editar scripts do framework foi descartado. Houve restauração temporária do nome original para validar a configuração antiga da base; o mesmo repositório foi devolvido ao endereço canônico antes do merge. corrigir o controle na fonte é a decisão. A main inicial não é um checkout do produto instalável. Falha de revisão, CI, publicação Wiki ou gate interrompe a manutenção. A janela 12:00–21:00 UTC continua em vigor; aprovação conversacional não altera autonomy.toml.

## Permissões
Mantém gate obrigatório, actions por SHA, tokens com escopo mínimo e production restrito à main com aprovação do dono. A operação não lê documentos privados, não muda permissões do produto e não aprova ambiente via API.

## Resultados
Main com controles coerentes para receber a release; fonte do programa e bytes da rc.2 preservados até o fluxo formal de publicação. Não declara produção concluída. Checklist, auditoria e flags ainda devem ser ligados à próxima candidata antes do Publish.

## Integração #52
A manutenção PR50 entrou na main em c3b6fdf. A tarefa #52 combina seus controles com o inventário integral da aplicação, preservando RF-0001/RF-0002 e acrescentando RF-0003. A ordem do dono autoriza leitor-avancado em production. Não há alteração de código do leitor, dependências ou testes protegidos; os testes operacionais recebem apenas a formatação existente. A candidata seguinte deve ser rc.3, sem sobrescrever rc.2. Produção ainda pendente dos portões e da aprovação do ambiente.

## Janela autorizada em 17/10/2026
O dono autorizou explicitamente publicar agora após o bloqueio horário da simulação39000293699. A janela vigente passa a03:00–21:00UTC (00h–18h de Brasília); horários12–21UTC descritos acima são históricos. Mudança limitada ao contrato, com ADR-0011, revisão e sincronização formal. A aprovação humana do ambiente production permanece obrigatória. [[docs-decisoes-ADR-0011-janela-publicacao]].

## Produção confirmada
Versão0.1.0 publicada pelo run39001345753 após aprovação humana, épico #15 em Done e milestone fechado. Tags/candidatas preservados, ZIP idêntico à rc.4 e procedência verificada. Manutenção posterior registra ícone canônico DOC-17 e apresentação da versão; seu delta não altera caminhos de artefato. A sincronização final segue o PR protegido, com teste CA-10 já aprovado na #47.
