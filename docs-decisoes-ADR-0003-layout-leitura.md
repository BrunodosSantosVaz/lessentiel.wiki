# ADR-0003 — Layout de leitura após reteste

Estado: aceito para implementar o pedido explícito do dono nesta conversa, em 15/10/2026; homologação visual pendente.

## Contexto
O dono confirmou o texto, mas pediu identidade visual do modelo privado, índice na lateral, Centralizado e largura até 100% do monitor. O layout anterior tinha grupos em coluna, índice dentro do cabeçalho e largura limitada a 1.000 px.

## Decisão
Aplicar os detalhes documentados no DESIGN: grupos horizontais, tipografia e cores neutras, Georgia nativa opcional, índice em coluna sticky no desktop e painel recolhível no móvel. Persistir center e widthMode full/custom, mantendo compatibilidade com largura numérica antiga. O modo full ocupa a área útil disponível, respeitando margens e índice. Sem novas dependências, permissões ou transmissão de conteúdo.

## Alternativas e consequências
Só aumentar o teto numérico não atenderia monitores largos; por isso há modo relativo. Manter índice no cabeçalho não atende o pedido e aumenta sua altura. A referência usa cantos6px/alvos menores; foram preservados raio14px e alvos44px vinculados aos aceites, sem copiar informações privadas. A igualdade visual exata não é alegada.

## Evidência
Commit inicial 6fed959 contém apenas quatro testes novos; os quatro falharam antes da implementação. A correção passou nove aceites intactos e treze regressões, além de tipos, lint e arquitetura. Edge155 Windows em perfil isolado foi usado com texto fictício para capturas. O aceite humano do novo ZIP ainda é necessário; primeira release não publicada.
