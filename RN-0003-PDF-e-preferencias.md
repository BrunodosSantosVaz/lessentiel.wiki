situacao: implementada-em-pacote-de-teste

# RN-0003 — PDF e preferências locais

Arquivos PDF de até 100 MB são abertos por seleção explícita e processados inteiramente no dispositivo com PDF.js. O texto selecionável é exibido no leitor; quando não há texto, a interface informa que o PDF não possui camada de texto e que OCR não faz parte do MVP.

Preferências e lista de sites automáticos ficam em `chrome.storage.local`. A leitura por ação explícita usa `activeTab`; a ativação automática solicita uma permissão opcional para a origem escolhida, verifica a permissão antes de injetar e permite removê-la nas preferências.
