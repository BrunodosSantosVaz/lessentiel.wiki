# Exceções e classificações de ferramentas

## CodeQL — asserções de testes, 17/10/2026
Nenhuma regra SEG-IA é dispensada. Alertas1/2 js/incomplete-url-scheme-check do PR46 são falsos positivos nas asserções de ausência de javascript:, conforme [[docs-decisoes-ADR-0010-codeql-testes]]. A revisão independente conferiu o sanitizador real e a whitelist de imagens. A dispensa é individual no estado dos alertas; scanners e testes continuam ativos. Não existe ignore global nem ampliação de protocolos.
