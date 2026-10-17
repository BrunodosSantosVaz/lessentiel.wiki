# ADR-0011 — Janela de publicação autorizada pelo dono

## Estado
Aprovada pelo dono em 17/10/2026.

## Contexto
A simulação Publish39000293699 da versão0.1.0 aprovou checklist, documentação, comunidade e changelog; recusou somente a janela12:00–21:00UTC. A candidata rc.3 tem revisão independente e difere da rc.2 homologada apenas em version_name.

## Decisão
Após a pergunta explícita sobre ajustar o contrato para publicar agora, o dono respondeu: “sim, pode publicar agora, eu autorizo”. Alterar apenas publish_window de12:00–21:00 para03:00–21:00UTC, correspondente a00h–18h de Brasília, incluindo o horário atual. Não há alteração de código funcional, permissões do produto, scanners, portões ou aprovação do ambiente.

## Alternativas
Esperar09h de Brasília foi a alternativa apresentada. O dono preferiu publicar agora. Não se usa relógio falso, edição do framework, bypass de ambiente ou merge manual da release.

## Consequências e validação
A janela ampliada fica registrada no contrato versionado; sua vigência acompanha o contrato existente. A alteração passa por manutenção revisada da main e sincronização com a release, preservando inventário completo da aplicação. Gerar candidata seguinte pois o SHA mudou; comparar seus bytes com rc.3 e validar CI, Wiki, checklist e simulação antes de disparar Publish. O dono confirma production pela interface do GitHub.
