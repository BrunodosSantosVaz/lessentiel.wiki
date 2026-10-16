# ADR-0006 — Controles compactos e leitura editorial

Status: solicitado/aprovado pelo dono em 16/10/2026 nesta conversa; implementação validada na CI; homologação do dono pendente.

## Contexto
O reteste #38 pede remover seletores redundantes no desktop, índice hierárquico, tamanho segmentado conforme captura local, imagens opcionais e popup utilizável. O complemento pede semântica HTML editorial sem múltiplas colunas.

## Decisão
Reutilizar os componentes e tokens existentes; setas só em grupos compactados; listas aninhadas no índice; base de 20px representada por 100%. Adicionar showImages booleano local e imagens sanitizadas sem URL executável até opt-in. Excluir publicidade reconhecível; manter referrerpolicy no-referrer. Preservar citações, listas, tabelas e código; CSS próprio em uma coluna. Fixar a largura da raiz do popup para evitar recorte durante o dimensionamento nativo. Sem dependências ou permissões novas.

## Consequências
Preferências anteriores de fonte são preservadas; imagens externas são carregadas apenas quando habilitadas. Não há garantia de bloqueio universal de publicidade. Regressões com Chromium e revisão independente são obrigatórias antes do merge; o pacote experimental ainda depende do teste do dono.
