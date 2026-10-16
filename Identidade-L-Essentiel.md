# Identidade L’Essentiel e homologação — #40

Nome e ícones foram fornecidos pelo dono em 16/10/2026. O repositório foi renomeado para BrunodosSantosVaz/lessentiel, preservando histórico, issues, PRs e quadro 33. Arquivos originais do dono permanecem em seu diretório de origem; cópias funcionais ficam em public/icons/light e dark, e a apresentação em assets/brand.

Popup, preferências, PDF, menus e manifesto exibem o novo nome. O tema do navegador seleciona o ícone claro/escuro nas páginas da extensão. O manifesto usa a variante clara, legível na barra; não há afirmação de detecção automática do tema da barra pelo service worker. Versão, licença MIT, autoria, privacidade e links oficiais aparecem em Sobre, com tradução e alvos de 44 px. Não há novas dependências ou permissões, e preferências existentes não foram renomeadas.

## Homologação
Candidata pretendida: v0.1.0-rc.1, gerada pelo Big Bang a partir da ponta revisada de develop. O build universal habilita o leitor para esse teste com o adaptador de testes desligado. A extensão continua sem backend e permite imagens externas apenas por opt-in. Os bloqueios de produção e flags do épico não foram removidos. A homologação no navegador do dono permanece pendente.

## Evidência e cobertura
Teste novo escrito antes da implementação: 04dc9ae. CA-08/09 adaptados somente ao nome com decisão de alteração registrada; regressão branding.spec.ts valida nome/ícones nos esquemas claro/escuro e telas, links/versão e conservação de preferências em 360 px. A validação de navegador ocorrerá na CI, pois Chromium local é bloqueado por setsockopt. Reprodução e correção#38 já foram aprovadas em9 aceites + 36 regressões.

## Pasta local
O ambiente permite gravar apenas dentro de mla e /tmp; não permite mover mla para uma irmã lessentiel em Projetos nem alterar seu .git protegido. A renomeação local será entregue como passo/helper concreto e não será declarada concluída antes da execução fora dessa restrição.
