# ADR-0001: Extensão Chromium local com WXT e pacote universal

- **Situação:** aceita por delegação explícita do dono até o pacote de teste
- **Data:** 2026-10-15
- **Decisores:** Bruno Vaz (delegação); Codex (seleção técnica documentada)

## Contexto e problema

O produto deve ler páginas web e PDFs locais, processar todo conteúdo no dispositivo e entregar uma extensão Chromium instalável sem serviços externos. O dono domina TypeScript e delegou as aprovações necessárias para obter um pacote local de teste.

## Fatores de decisão

- Manifest V3, distribuição Chromium e empacotamento local repetível.
- Baixo número de dependências e manutenção ativa.
- Permissões mínimas, sem envio de conteúdo.
- Integração de leitura de páginas e PDFs.

## Opções consideradas

1. WXT + TypeScript + DOM nativo: framework ativo que gera Manifest V3, suporta Chromium e cria ZIP; menor carga de abstração para uma única interface.
2. Plasmo + React + TypeScript: integração pronta, mas o repositório oficial classifica o framework como alpha, elevando risco de manutenção.
3. Vite + TypeScript e APIs Chromium cruas: dependências menores, mas exige construir e manter manualmente entrypoints, manifest e empacotamento.

## Decisão e justificativa

Escolhida: **WXT + TypeScript + DOM nativo**, com Readability, DOMPurify e PDF.js. O WXT reduz o trabalho de manifesto e pacote sem impor framework de UI; DOM nativo mantém a extensão pequena e usa Shadow DOM para isolar estilos. Para ação manual em páginas, usar `activeTab` e `scripting`; solicitar permissões de host opcionais apenas quando o usuário ativar sites automáticos. Para PDF local, o usuário escolhe arquivo via seletor e o PDF.js recebe seus bytes, evitando acesso amplo ao sistema de arquivos.

## Consequências

### Positivas

- Custo operacional previsto de R$0: sem hospedagem ou serviços externos.
- ZIP universal testável em Chromium sem publicar em loja.
- Acesso à aba condicionado à ação explícita; sites automáticos dependem de concessão específica.
- Dependências de extração e PDF processam dados localmente.

### Negativas

- O utilizador precisa instalar manualmente por `Load unpacked`; não é instalação de loja.
- Node.js 22.13+ necessário no ambiente de desenvolvimento para WXT atual.
- Site automático precisa solicitar permissão por origem e pode não cobrir páginas internas do navegador ou páginas que bloqueiam content scripts.
- A proposta de hoje é um build experimental; desempenho, acessibilidade e compatibilidade completos exigem validação antes de homologação.

## Referências

- Pesquisa da F2 em `docs/pesquisa/f2-stack.md`.
- [WXT: introdução e suporte a navegadores](https://wxt.dev/)
- [WXT: CLI e comando ZIP](https://wxt.dev/api/cli/wxt-zip)
- [Chrome: privacidade, activeTab e permissões opcionais](https://developer.chrome.com/docs/extensions/develop/security-privacy/user-privacy)
- [Mozilla Readability: sanitização de conteúdo não confiável](https://github.com/mozilla/readability)
- [PDF.js: API display e processamento local](https://mozilla.github.io/pdf.js/getting_started/)
