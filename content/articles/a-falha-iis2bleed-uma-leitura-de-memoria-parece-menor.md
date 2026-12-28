---
title: "A falha IIS2Bleed: uma leitura de memória parece menor até aparecer uma chave de cifra lá dentro"
date: "2026-12-18"
category: "Vulnerabilidades"
slug: "a-falha-iis2bleed-uma-leitura-de-memoria-parece-menor"
summary: "A 16 de dezembro a Microsoft atualizou o seu aviso sobre uma falha no controlador HTTP.sys do núcleo do Windows para dizer que tinha «evidência fiável» de exploração nessa data. A falha é seguida como CVE-2026-145705 e conhecida como IIS2Bleed, tem pontuação 7,5 e tinha sido corrigida no Patch Tuesday de dezembro, segundo a SecurityWeek."
cover: "/assets/covers/a-falha-iis2bleed-uma-leitura-de-memoria-parece-menor.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A 16 de dezembro a Microsoft atualizou o seu aviso sobre uma falha no controlador HTTP.sys do núcleo do Windows para dizer que tinha «evidência fiável» de exploração nessa data. A falha é seguida como CVE-2026-145705 e conhecida como IIS2Bleed, tem pontuação 7,5 e tinha sido corrigida no Patch Tuesday de dezembro, segundo a SecurityWeek. O site noticiou também que a agência norte-americana CISA a acrescentou ao catálogo de vulnerabilidades exploradas conhecidas e ordenou às agências federais que corrigissem antes de 19 de dezembro.

Na classificação técnica a falha é uma leitura fora dos limites: o atacante lê memória que não é sua, remotamente e sem autenticação, de um processo com privilégios superiores aos seus. Esta classe tem uma reputação enganadora. É lida como «fuga de informação» e por isso colocada no fim da lista de prioridades, quando na verdade é o roubo de segredos. O que o atacante lê não é texto em trânsito mas o conteúdo de memória de um servidor que corre uma aplicação web.

Investigadores da HWG Sababa e da Equixly, Pietro Foroni, Daniele Farronato e Alessio Dalla Piazza, disseram que a falha permite a fuga de machineKeys, a chave que o IIS usa para assinar o estado de sessão, junto com cadeias de ligação a bases de dados, ficheiros em cache e conteúdo de páginas de outros utilizadores. A 8 de dezembro publicaram detalhes técnicos e uma demonstração funcional de exploração, segundo a SecurityWeek.

A frase que eleva a falha de «moderada» a «grave» é esta: a chave que fugiu é a que protege o objeto de estado que o ASP.NET desserializa em cada pedido. Quem tem a chave pode fabricar estado corretamente assinado, e quem o pode fazer pode levar o servidor a desserializar dados à sua escolha, um caminho que termina em execução remota de código. Uma falha lida como leitura de memória torna-se o primeiro elo de uma cadeia que acaba em controlo total do servidor.

A causa técnica direta é mais precisa do que a palavra «erro». Segundo a descrição dos investigadores, há um contador de intervalo obsoleto no HTTP.sys: depois de descartar um intervalo impossível, o controlador usa ainda o contador original para construir a resposta, pelo que a parte extra da resposta se estende para além do buffer do ficheiro para memória adjacente. O erro está na contabilidade, não na verificação de identidade, e é por isso que nem palavra-passe nem firewall protegem.

A população exposta não é todo o servidor IIS mas as aplicações que usam HTTP.sys para servir tráfego HTTP/2 ou HTTP/3 com processamento de intervalos, ou seja pedidos que pedem parte de um ficheiro. É exatamente a função de que precisam os sites de media, ficheiros e relatórios, e muitas vezes são pontos finais abertos sem conta de utilizador, porque o seu trabalho é entregar um ficheiro a qualquer visitante. Quem pensa que o seu servidor está fora de perigo porque não expõe o IIS ao mundo deve fazer uma pergunta: serve ficheiros por intervalos sobre HTTP/2?

A falha tem um contexto que a torna mais perigosa do que parece. Apareceu nas notícias ao lado de outras duas: CVE-2026-142748 no .NET Framework, conhecida como NemesIIS, e CVE-2026-105519 no IIS, explorada como dia zero. A ConnectWise disse que os atacantes começaram a varrer servidores expostos a 11 de dezembro, e a Health-ISAC publicou nesse dia um relatório que menciona «um relato de membro sobre exploração ativa» da falha. Segundo o site alemão heise, um worm já se propaga pelo NemesIIS.

Essa cronologia significa que a janela de exposição não abriu no dia do patch mas no dia em que o exploit funcional foi publicado, 8 de dezembro. Quem corrigiu no Patch Tuesday ficou protegido da exploração seguinte; quem corrigiu depois de 16 de dezembro deixou a porta aberta pelo menos oito dias a uma ferramenta publicada, e a uma varredura que começou no dia 11.

A decisão de um administrador de sistemas não termina no patch. O primeiro passo é corrigir de imediato, e as agências federais são obrigadas a fazê-lo antes do dia 19. O segundo passo importa mais: tratar cada segredo que passou pela memória desse servidor como exposto, começando pelas machineKeys. Rodar a machineKey invalida todo o estado de sessão existente, uma medida incómoda porque expulsa utilizadores, e é por isso que costuma ser adiada, que é exatamente com o que um atacante conta.

O terceiro passo é procurar nos registos a cadeia: pedidos com cabeçalhos de intervalo estranhos ou sobrepostos, depois pedidos posteriores com estado corretamente assinado que a aplicação não criou, depois atividade invulgar do processo do serviço web. O quarto é restringir o acesso do servidor a redes de confiança onde possível, porque a falha é explorada remotamente sem conta.

Para quem não pode corrigir de imediato, a alternativa citada pela SecurityWeek é desativar HTTP/2 e HTTP/3 no HTTP.sys, com aviso explícito: as aplicações que dependem desses protocolos deixam de funcionar. É uma escolha real de engenharia e não uma solução mágica, porque troca exposição por paragem, e a decisão pertence a quem sabe que serviço corre sobre que protocolo.

A pontuação merece uma pausa. Um 7,5 é classificado «alto» e não «crítico», e ainda assim a CISA listou-a e exigiu correção em dois dias. A razão é que a pontuação mede o impacto da falha em si, não o seu impacto dentro de uma cadeia. Uma falha que entrega uma chave abre outras portas, e o seu efeito não se mede pelo que faz mas pelo que outros fazem por causa dela. É uma fraqueza permanente dos sistemas de pontuação que se leem como se fossem decisões.

O que continua desconhecido deve ser dito: quantos servidores foram realmente explorados, se a chave roubada foi usada para executar código antes da correção e quem está por trás da exploração. A Microsoft não publicou indicadores detalhados, e a CISA nada disse sobre a identidade dos atacantes. O que está estabelecido é que uma falha de leitura no núcleo de um serviço web se tornou um caminho para execução de código, e que o patch fechou o caminho sem fechar a possibilidade de alguém já o ter percorrido.

Mais neste site: o regresso da ZTE à Síria, a Proteção Avançada da Google e a cifra resistente ao quântico.

Também em árabe: النسخة العربية · e em inglês: English version.
