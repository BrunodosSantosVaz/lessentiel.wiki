# ADR-0007 — Identidade L’Essentiel e primeira homologação

Status: solicitado/aprovado pelo dono em 16/10/2026; implementação/revisão em andamento.

## Contexto e decisão
O dono pediu L’Essentiel, renomeação do repositório/pasta, uso de seus ícones, informações do sistema, apresentação do GitHub e primeira release em homologação. Adotar lessentiel como slug ASCII. Copiar assets fornecidos antes de referenciá-los; preservar as duas variantes. Marca serifada e paleta neutra derivam dos ícones; manter a tipografia e os temas de leitura aprovados. Preservar chaves/IDs internos para evitar perda de preferências. Sobre usa versão nativa, links constantes HTTPS com isolamento de aba e traduções.

O perfil compiled passa a gerar o pacote experimental habilitado para homologação. BB_RC identifica o sufixo version_name; MLA_TEST_MODE=false exclui hosts/adaptadores de teste. Não há publicação estável ou aprovação de production nesta decisão: QA humano, bloqueios de produção e decisão de flag continuam necessários. A página pública pode usar develop durante homologação; main continua protegida para produção e deve voltar a ser padrão antes da primeira publicação estável.

## Consequências
Links antigos do GitHub redirecionam, mas documentação e configuração passam a usar a URL nova. O diretório pai local não é gravável nesta sessão; entregar helper seguro sem alegar renomeação realizada. Não adicionar dependências, alterar o contrato autônomo ou enfraquecer testes. Proposta é revisada independentemente e a candidata permanece aguardando o teste do dono.
