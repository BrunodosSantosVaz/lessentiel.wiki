# Glossário português ↔ código

| Termo | Identificador / termo no código | Significado |
| --- | --- | --- |
| Artigo extraído | `extractArticle` | Conteúdo principal lido e sanitizado a partir da página |
| Painel de leitura | `toggleReader` / `reader-panel.ts` | Interface de leitura em Shadow DOM |
| Preferências | `readerPreferences` | Tema, fonte, dimensões, alinhamento, velocidade e idioma locais |
| Site automático | `automaticSites` | Padrão de origem autorizado para ativar o leitor |
| Ativação manual | `activateTab` | Injeção do leitor após ação explícita |
| Permissão opcional | `browser.permissions` | Acesso a uma origem concedido pelo navegador |
| PDF local | `pdfjs.getDocument` | Arquivo escolhido pelo seletor e interpretado no dispositivo |
| Índice | `index` | Navegação pelos títulos do artigo |
| Flag de leitura | `leitor-avancado` / `__READER_ENABLED__` | Liberação do comportamento, resolvida na compilação |
| Candidata | `vX.Y.Z-rc.N` | Artefato identificado para homologação antes da promoção |
