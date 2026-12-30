---
title: "Um fornecedor, mil lojas: a violação da Yotpo chega a clientes da IKEA, Casio e Patagonia"
date: "2026-12-30T11:33:32+03:00"
category: "أمن الشركات"
slug: "yotpo-vendor-breach-ikea-casio-patagonia"
summary: "A 10 de dezembro a empresa de software Yotpo informou os clientes de um incidente de segurança e dois dias depois enviou um relatório dizendo que um terceiro não autorizado acedeu a dados de \"algumas das lojas dos nossos clientes\". Depois as lojas começaram a escrever aos comprad"
cover: "/assets/covers/yotpo-vendor-breach-ikea-casio-patagonia.webp"
tags: ["Yotpo", "cadeia de abastecimento", "IKEA", "Casio", "dados de clientes", "comércio eletrónico", "aviso de violação"]
---

A 10 de dezembro a empresa de software Yotpo informou os clientes de um incidente de segurança e dois dias depois enviou um relatório dizendo que um terceiro não autorizado acedeu a dados de "algumas das lojas dos nossos clientes". Depois as lojas começaram a escrever aos compradores, uma a uma. A Casio disse a 22 de dezembro que até 1,35 milhões de registos de clientes no Japão, Estados Unidos e Reino Unido podem ter sido afetados. O Ingka Group, dono da IKEA, publicou um comunicado a 18 de dezembro. Na Alemanha receberam avisos clientes da Flaconi, Barbour, Patagonia, Caseking, Asgoodasnew e Liverpool FC. Segundo a heise, cerca de 935 mil clientes da IKEA na Bélgica e 723 mil na Suíça podem estar afetados.

A Yotpo não é uma loja. É uma empresa de software fundada em Israel em 2011 e agora sediada em Nova Iorque, que vende newsletters, programas de fidelização e avaliações de produtos, e afirma que mais de 35 mil marcas em cem países a usam, com integrações por API em sistemas como Shopify e Salesforce. Guarda dados de clientes de milhares de lojas num só lugar, e daí vem o tamanho do incidente.

A condição técnica não foi uma falha complexa mas uma decisão de desenho. Quando os dados de lojas diferentes vivem na mesma infraestrutura, a separação entre inquilinos passa a ser uma regra no código e não um muro. Quem chega à camada de dados não obtém uma loja mas o que as suas consultas permitirem. Críticos na Alemanha notaram que o acesso a dados de várias lojas não indica separação eficaz, e que uma marca como a Barbour disse que já não usa o fornecedor, ou seja, os dados afetados são de vendas antigas, e esses dados antigos ficaram onde estavam.

Os dados são nomes, moradas de envio, e-mails, telefones e informação sobre encomendas e produtos. A empresa e as lojas dizem que dados de pagamento e palavras-passe não foram afetados. É provavelmente verdade e não resolve o problema: um nome com morada, e-mail e histórico de compras basta para construir uma mensagem de phishing credível, porque sabe o que comprou e quando, conhece o seu primeiro nome e a loja em que confia.

Para o leitor árabe há um detalhe prático: muitas destas lojas enviam para o Golfo, Egito e Jordânia, e quem comprou na IKEA ou numa loja europeia de moda pode estar nessas listas sem aviso claro, porque o aviso segue a política da loja e não a do fornecedor. A empresa disse que o acesso está contido e que exige autenticação multifator a todas as contas de clientes, ou seja, às contas das lojas e não dos compradores: isso protege o painel e não protege o cliente de uma mensagem com o nome da loja e o número da sua encomenda antiga.

Quem pensa estar fora de alcance é o pequeno comerciante numa plataforma pronta que diz que os seus dados estão com um fornecedor global. Na prática é parceiro da responsabilidade: foi ele que recolheu os dados, o seu cliente vai perguntar-lhe primeiro e ele enfrentará o regulador do seu país. O fornecedor pede desculpa e o comerciante paga o preço regulatório.

A decisão para os comerciantes tem três pontos. Primeiro, perguntar a cada fornecedor que guarda dados de clientes pelo modelo de separação, prazo de conservação e o que fica depois do contrato. Segundo, recolher menos: um histórico de encomendas antigo não é um ativo, é uma obrigação. Terceiro, preparar um aviso nas línguas em que vende, porque um aviso tardio parece pior ao regulador do que o próprio incidente.

Ao utilizador serve agora desconfiar de mensagens que nomeiam uma encomenda antiga, não clicar em links de remetentes que conhecem as suas compras, abrir o site por sua conta, mudar a palavra-passe e vigiar a conta bancária.

A lição mais ampla é que a cadeia de abastecimento digital é mais curta do que pensamos: uma loja em Riade pode depender de uma plataforma em Nova Iorque, que depende de um fornecedor de analítica em Telavive, que depende de um serviço na nuvem em Dublin. Quando cai um elo, cai o nome que o cliente conhece.
