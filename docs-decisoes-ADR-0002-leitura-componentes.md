# ADR-0002 — Extração de componentes abertos e barra compacta

Data: 15/10/2026. Estado: implementação em revisão na correção #26; primeira release ainda bloqueada.

## Contexto e autorização

O dono testou o ZIP experimental no Edge, relatou texto composto só de pontuação/controle em uma página do MSN e pediu uma barra semelhante à sua referência HTML local. A referência é usada apenas visualmente, sem copiar seus dados. O pedido autoriza rever a barra; identidade, famílias de fonte e limites de leitura permanecem.

## Decisão

Montar uma cópia inerte da árvore composta, incluindo raízes abertas e slots, antes de Readability. Excluir conteúdo executável durante a cópia, preservar metadados editoriais e JSON-LD apenas como dados inertes limitados e manter DOMPurify na fronteira de exibição. Limitar recursos e rejeitar fragmentos sem texto útil. Fechar o painel existente antes de tentar uma nova extração.

Agrupar os controles existentes numa barra plana e compacta. Manter alvos de 44 px, foco visível e o raio de 14 px usado pelo design e pelos testes; aplicar o tema a toda a tela e anunciar seleção. Medir a altura real para posicionar os títulos do índice. Não incluir biblioteca ou dependência nova.

## Alternativas e consequências

- Aumentar o limite do Readability não resolveria a ausência do conteúdo, porque `cloneNode` omite raízes Shadow DOM.
- Fazer uma chamada a uma API do MSN acoplaria a extensão a um serviço e mudaria a política de processamento local; foi descartado.
- Um seletor fixo só para `cp-article` resolveria apenas esse site. A cópia da árvore composta atende outros componentes abertos.
- Copiar o documento original ou executar seus scripts no leitor ampliaria riscos. A cópia inerte e a sanitização preservam o isolamento.
- Componentes fechados, documentos acima dos limites e texto ainda não carregado continuam indisponíveis. O comportamento em navegador real precisa de homologação do novo ZIP, mesmo com os testes automatizados passando.
