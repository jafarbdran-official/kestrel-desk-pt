---
title: "Três saltos entre si e a empresa cujos dados foram divulgados: a história de 86 565 contadores elétricos"
date: "2026-12-20"
category: "Vazamentos de dados"
slug: "tres-saltos-entre-si-e-a-empresa-cujos-dados-foram"
summary: "A 18 de dezembro, a elétrica japonesa Shobu Electric Power Grid publicou, com a Shobu Seki, um aviso conjunto em que dizia que informações de clientes podiam ter sido divulgadas, não dos seus sistemas, mas dos sistemas de um fornecedor de peças do seu fornecedor."
cover: "/assets/covers/tres-saltos-entre-si-e-a-empresa-cujos-dados-foram.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A 18 de dezembro, a elétrica japonesa Shobu Electric Power Grid publicou, com a Shobu Seki, um aviso conjunto em que dizia que informações de clientes podiam ter sido divulgadas, não dos seus sistemas, mas dos sistemas de um fornecedor de peças do seu fornecedor. A elétrica compra os contadores à Shobu Seki, a Shobu Seki compra peças à Osaki Electric, e esta sofreu um ataque de ransomware a 17 de novembro e comunicou a 16 de dezembro que a informação guardada nos seus sistemas podia ter sido divulgada, segundo o próprio aviso e uma reportagem de um site especializado no dia seguinte.

O número anunciado pela empresa é de 86 565 registos: 70 259 clientes particulares e 16 306 clientes comerciais. Os dados possíveis são o nome do cliente, alguns com informação que pode permitir identificar a morada, o número de cliente, o tipo de contrato, o histórico de alterações do contrato e as leituras do contador. A elétrica disse que ainda não confirmou que a divulgação tenha ocorrido, e que notificou a autoridade japonesa de proteção de informação pessoal.

A ideia que merece atenção não é o número mas o caminho. Três saltos separam o cliente da entidade atacada: o cliente trata com a elétrica, a elétrica tratou com o fabricante dos contadores, e o fabricante tratou com o fornecedor de peças. E os dados que chegam ao último elo não lhe foram enviados para serem divulgados, mas porque são necessários ao fabrico: as especificações do contrato, o seu tipo e a leitura do contador determinam que contador é instalado e como é configurado.

Isso significa que a pergunta «quem tem os meus dados?» passou a ser uma pergunta sem resposta simples. O cliente conhece o nome da elétrica, não conhece a Shobu Seki e nunca ouviu falar da Osaki. E quando o último elo é atacado, o aviso oficial vem do primeiro, os dados do quarto, e a responsabilidade reparte-se por dois contratos que ninguém conhece.

O valor real dos dados divulgados aqui são as leituras do contador, o tipo a que normalmente não se presta atenção. A leitura de um contador elétrico não é apenas um número de consumo, mas um indicador de presença ou ausência em casa, das horas de trabalho e da mudança de padrão de semana para semana. Quem tem uma série de leituras de uma casa pode deduzir o que os nomes e os números não dizem: quando a casa está vazia. Por isso uma série de leituras é mais perigosa do que uma fatura: a fatura diz quanto se consumiu, a série diz quando estava alguém.

A elétrica disse no seu aviso que trabalhará com os ministérios competentes e com a autoridade de proteção de informação pessoal, e pediu aos clientes cautela perante qualquer tentativa de se fazer passar pela empresa ou pelo fabricante. Esse pedido não é uma formalidade: quem tem o nome do cliente, o número de membro e o tipo de contrato pode construir uma mensagem que exija atualizar dados ou pagar valores, usando detalhes verdadeiros que a tornam convincente.

A Osaki disse na sua comunicação que a produção, o envio de encomendas existentes e o tratamento de novas encomendas voltaram ao normal desde 10 de dezembro, que parte da informação que conserva foi de facto divulgada, que a informação da elétrica não estava entre o material publicado na internet no momento do seu aviso, e que o volume de dados transferidos para fora continua em investigação. A fórmula é precisa e deve ser lida tal como está: «não estava entre o publicado» não é «não foi divulgada».

A diferença entre as duas frases é a diferença entre um incidente confirmado e um incidente possível, e também a diferença entre dois avisos. A elétrica fala de «possibilidade» porque a investigação não terminou, e a Osaki de uma divulgação confirmada porque ocorreu. O cliente que lê os dois comunicados entende que a verdade está entre eles, e que ninguém sabe ainda se os dados dos contadores saíram.

A decisão de que um responsável de uma empresa de serviços públicos precisa resume-se a cinco passos. O primeiro: inventariar cada fornecedor, não só o direto, mas todos por quem passa alguma parte dos dados dos clientes. O segundo: definir no contrato que dados são partilhados, para quê e até quando são guardados, porque os dados partilhados «para fabrico» costumam ser partilhados como ficheiro completo e não como campos concretos. O terceiro: reduzir o que se partilha: o fabricante de peças precisa do nome do cliente, ou de um identificador, um número de contrato e uma leitura? O quarto: que exista uma via de notificação obrigatória do último elo ao primeiro, porque quem descobre a intrusão não é quem possui os dados dos clientes. O quinto: testar essa cadeia antes do incidente, fazendo a cada fornecedor uma única pergunta: que dados dos nossos clientes guarda, e sabe que os tem?

Há uma lição sobre o calendário. O ataque foi a 17 de novembro, e o aviso sobre a possível divulgação a 16 de dezembro, quase um mês. Esse mês é o tempo de que um fornecedor do terceiro elo precisou para saber o que guardava. O cliente não soube nada durante esse tempo, e continua hoje sem saber se os seus dados saíram.

O que não se sabe: se os dados dos contadores foram realmente divulgados, quantos clientes foram afetados se foram, e quem está por trás do ataque. O que está estabelecido é que um ataque a um fornecedor de peças chegou aos dados de clientes de uma elétrica através de dois saltos, que o que pode ter saído são nomes, números de contrato e leituras, que o aviso chegou um mês depois, e que o cliente ainda não sabe se está entre os 86 565 ou fora deles.

Mais neste site: a fuga da Montbell, a multa de 2,7 milhões a uma empresa de entregas e as oito falhas do MiCollab.

Também em árabe: النسخة العربية.
