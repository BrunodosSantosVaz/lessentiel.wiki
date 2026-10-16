situacao: implementada-em-pacote-de-teste

# RN-0003 — PDF e preferências locais

Arquivos PDF de até 100 MB e 1.000 páginas são abertos por seleção explícita e processados inteiramente no dispositivo com PDF.js. O texto selecionável é exibido no leitor completo, com os mesmos controles de leitura das páginas web; quando não há texto, a interface informa que o PDF não possui camada de texto e que OCR não faz parte do MVP.

Preferências e lista de sites automáticos ficam em `chrome.storage.local`. A leitura por ação explícita usa `activeTab`; a ativação automática solicita uma permissão opcional para a origem escolhida, verifica a permissão antes de injetar e permite removê-la nas preferências.

**Histórico — substituído por [[RN-0006-PDF-manual]] quanto à ativação de PDF.** O processamento local, os limites e as preferências desta RN continuam válidos.

Complemento #36: com acesso file:// liberado no navegador e automação local ligada, HTML/PDF locais devem ativar a leitura ao concluir a abertura. PDF é processado na página da extensão, aceitando somente source file:// com caminho .pdf e os limites existentes de 100 MB/1000 páginas; fechar devolve ao original sem ciclo. A automação pode ser desligada sem impedir ativação manual. Não há entrada PDF no popup. [[Leitura-local-e-acabamento]].
