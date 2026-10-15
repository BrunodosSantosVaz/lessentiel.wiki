# Segurança e privacidade

## Compromisso de privacidade

O texto de páginas e PDFs é processado localmente, de forma transitória, e não é enviado nem persistido. Preferências e lista de sites automáticos ficam no armazenamento local do navegador.

## Entradas não confiáveis

HTML de páginas e arquivos PDF podem ser hostis. A extração web usa Readability e DOMPurify, restringe esquemas de URL e exibe a cópia em Shadow DOM. PDF.js e seu worker são incluídos localmente; o texto do PDF é inserido por `textContent`. O seletor limita o arquivo a 100 MiB e o parser recusa mais de 1.000 páginas. Essas medidas não significam garantia contra todo documento malicioso.

## Permissões

A leitura por ação explícita usa `activeTab` e injeção sob demanda. Ativação automática requer permissão de host opcional, específica e removível.

## Estado

A análise STRIDE e o nível ASVS L2 foram definidos no épico #15. CA-02 verifica neutralização de scripts/handlers e ausência de requisições HTTP/HTTPS externas no contexto sintético; os demais cenários e limites estão em [[Aceite-do-MVP]]. Os scanners e o `gate` do SHA de cada entrega permanecem necessários. Esta documentação não declara auditoria ASVS completa nem homologação em Edge/Brave.

O pacote experimental é separado do modo de testes. Não deve ter hosts concedidos permanentemente nem o adaptador de permissões de teste. O [[inventário de dados|Inventario-de-dados]] descreve armazenamento, retenção e exclusão. Não há login, banco, backend nem operações financeiras; controles de autenticação de servidor e testes entre contas não se aplicam ao MVP local.
