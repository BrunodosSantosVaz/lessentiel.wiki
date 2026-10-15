# Segurança e privacidade

## Compromisso de privacidade

O texto de páginas e PDFs é processado localmente, de forma transitória, e não é enviado nem persistido. Preferências e lista de sites automáticos ficam no armazenamento local do navegador.

## Entradas não confiáveis

HTML de páginas e arquivos PDF podem ser hostis. O produto deve sanitizar a saída HTML, bloquear esquemas executáveis, limitar recursos processados e tratar falhas de leitura. O conteúdo não é executado como código da extensão.

## Permissões

A leitura por ação explícita usa `activeTab` e injeção sob demanda. Ativação automática requer permissão de host opcional, específica e removível.

## Estado

A threat model e o nível ASVS L2 foram definidos na Fundação. As medidas serão verificadas contra o código e pacote compilado antes de homologação. A lista de segurança permanece local no projeto e as orientações públicas não substituem uma auditoria concluída.
