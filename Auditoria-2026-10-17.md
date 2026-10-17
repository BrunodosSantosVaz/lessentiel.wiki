# Auditoria de segurança — primeira produção — 17/10/2026

Escopo: extensão local L’Essentiel candidata0.1.0-rc.2, SHA17b0884a8d34a2861112e81c4a1108cf41d7a539. Revisão independente /root/review_production_46, sem escrita ou varredura em sites externos. Nível definido: ASVS L2; não equivale a certificação completa.

## Ferramentas e evidências
CI38858455941/security116835095798 passou no SHA exato: Gitleaks sobre96commits, Opengrep, OSV e checagem do pacote compilado. Candidate38858456076 concluiu testes/build/publicação. CodeQL38858460306 analisou com sucesso; agregado116835631471 acusou dois altos em testes, classificados independentemente como falsos positivos (ADR-0010). Não confundir analisar verde com ausência de alertas. Não foi encontrado segredo nem vulnerabilidade alta/crítica explorável nos fluxos examinados. Trivy/ZAP não se aplicam: sem contêiner ou servidor HTTP de staging.

## Garantias e aplicabilidade
- SEG-IA-01: sem banco, cliente de banco ou tabelas; browser_database=false.
- SEG-IA-02/03: sem backend, contas, recursos multitenant ou consulta por ID. Acesso é controlado pelas permissões do navegador; PDF remoto rejeitado antes do fetch em entrypoints/pdf/main.ts:134.
- SEG-IA-04: varredura de histórico/fontes/pacote executada; nenhum segredo observado nos arquivos revisados.
- SEG-IA-05: sem login/cadastro/recuperação/resgate/endpoints caros. Limites locais: HTML50milnós/5milhõescaracteres/profundidade100; PDF100MB/1000páginas.
- SEG-07/09/12: DOMPurify obrigatório (extract-article.ts:134), PDF inserido como textContent (pdf/main.ts:96), limite antes do processamento e consentimento nativo para file://.
- ASVS L2 aplicável: conteúdo hostil, permissões, armazenamento local, dependências e integridade da entrega. SQL, autenticação, migrações, cookies, CORS servidor, CAPTCHA e contêiner não existem neste produto.

## Achados e pendências
Nenhuma issue de vulnerabilidade explorável criada: não houve achado comprovado que a justificasse. Dois alertas de teste exigem registro individual de falso positivo. Publicação ainda reprovada por checklist ausente, main desatualizada (#49), janela12–21UTC, flag/descritivo operacional e aprovação do ambiente production. Essas pendências são de entrega, não resultados limpos presumidos. [[Bootstrap-producao]]; [[Excecoes-de-padroes]].
