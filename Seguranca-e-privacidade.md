# Segurança e privacidade

## Compromisso de privacidade

O texto de páginas e PDFs é processado localmente, de forma transitória, e não é enviado nem persistido. Preferências e lista de sites automáticos ficam no armazenamento local do navegador.

## Entradas não confiáveis

HTML de páginas e arquivos PDF podem ser hostis. O produto deve sanitizar a saída HTML, bloquear esquemas executáveis, limitar recursos processados e tratar falhas de leitura. O conteúdo não é executado como código da extensão.

## Permissões

A leitura por ação explícita usa `activeTab` e injeção sob demanda. Ativação automática requer permissão de host opcional, específica e removível.

## Extração de componentes — #26

Raízes Shadow DOM abertas são tratadas como conteúdo não confiável, com as mesmas regras do DOM comum. A extração monta um documento sem contexto de navegação; não executa scripts nem construtores de componentes. Slots são copiados uma vez pela árvore composta. Scripts executáveis, estilos, frames e o próprio painel são excluídos da cópia, e DOMPurify continua sanitizando atributos, esquemas de URL e HTML antes da exibição (SEG-07, SEG-09).

O limite é de 50.000 nós, cinco milhões de caracteres copiados e profundidade 100. Se excedido, não se apresenta artigo parcial. Raízes fechadas e conteúdo que a página ainda não carregou permanecem fora do alcance; não há chamada externa para obter conteúdo. Testes com dados fictícios verificam os casos de sanitização e preservação da página em [[Correcao-26]].

## Estado da validação

A threat model e o nível ASVS L2 foram definidos na Fundação. As medidas serão verificadas contra o código e pacote compilado antes de homologação. A lista de segurança permanece local no projeto e as orientações públicas não substituem uma auditoria concluída.

Metadados editoriais são copiados apenas como elementos `meta` inertes; nenhum `http-equiv` é mantido. JSON-LD é preservado como dado em até dez blocos limitados a 100.000 caracteres, dentro do orçamento global, e interpretado pelo Readability sem execução. Nenhum script da origem é inserido no painel.

O [[inventário de dados|Inventario-de-dados]] relaciona texto transitório, preferências, domínios e permissões locais, com retenção e exclusão. A suíte de nove aceites e vinte e uma regressões após #34 passou; isso não equivale a uma auditoria ASVS completa nem substitui a homologação humana pendente.
