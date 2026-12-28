---
title: "Lotte On na Coreia: dados de 7,14 milhões de membros vazaram, incluindo senhas de entrada compartilhadas e códigos de desembaraço aduaneiro"
date: "2026-12-14"
category: "Vazamentos de dados"
slug: "lotte-on-na-coreia-dados-de-7-14-milhoes-de-membros"
summary: "A Lotte On, plataforma de comércio eletrônico operada pela Lotte Shopping na Coreia do Sul, informou que os dados de cerca de 7,14 milhões de membros foram expostos num incidente iniciado em 5 de dezembro, segundo a Yonhap, a Chosun e o Financial News."
cover: "/assets/covers/lotte-on-na-coreia-dados-de-7-14-milhoes-de-membros.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

Em aviso no site em 10 de dezembro, a empresa disse ter confirmado o vazamento de dados de clientes por volta das 10h de 5 de dezembro por acesso externo não autorizado, e que o ataque usou "chamadas de sistema anômalas" de fora da companhia para realizar logins ilegais. Afirmou que o número de membros afetados identificados até agora é de cerca de 7,14 milhões, que 3,36 milhões deles tinham exposta apenas a Connecting Information, usada para identificar uma pessoa, e que 3,78 milhões tinham também informações de associação expostas.

É aí que aparece a diferença entre vazamentos, porque a lista de campos expostos é mais ampla do que se esperaria: nome, celular, e-mail, identificador de usuário, data de nascimento, sexo, número de cliente LOTTE Members, código pessoal de desembaraço aduaneiro, informações de entrega e endereço de entrega com números de contato, a senha compartilhada de entrada do prédio, informações de conta de reembolso e detalhes de pedidos.

Dois campos dessa lista merecem atenção especial. O primeiro é a senha compartilhada de entrada, o código que abre a porta de um edifício ou condomínio e normalmente é compartilhado por todos os moradores. Seu vazamento não atinge só o titular, mas todos que moram no mesmo prédio, porque entrega o conhecimento do código que deveria proteger uma entrada física. O segundo é o código pessoal de desembaraço aduaneiro, identificador usado em procedimentos alfandegários e explorado para se passar por alguém ao importar remessas ou agir em seu nome.

A Lotte On disse que soube do incidente por volta de 7 de dezembro, bloqueou imediatamente o endereço IP e o caminho de acesso do atacante, comunicou o caso a órgãos como a Agência de Internet e Segurança da Coreia e a Comissão de Proteção de Dados Pessoais, e pediu à polícia para investigar a causa e eventuais danos adicionais. Acrescentou que está notificando clientes no site e enviando avisos individuais, e que conduz uma investigação completa das interfaces de programação usadas para conectar sistemas externos.

Em comunicado citado por jornais coreanos, Choo Dae-sik, diretor-presidente da Lotte E-commerce, disse: "Peço sinceras desculpas por não ter conseguido proteger as preciosas informações pessoais dos nossos clientes", acrescentando que a empresa evitaria novos vazamentos e a propagação de danos e reforçaria seu sistema de segurança para que o incidente não se repita.

A empresa observou que limites técnicos impedem identificar quais campos vazaram para cada cliente, por isso notificou todos sobre todos os campos que podem ter sido expostos. A escolha é compreensível em nome da transparência, mas coloca o peso sobre o membro: quem recebe uma lista de dez campos não sabe quais se aplicam a si e precisa tratar todos como expostos.

A pergunta que se impõe é por que uma plataforma de comércio eletrônico guarda o código de entrada compartilhado de um prédio residencial. A resposta usual é que o código é pedido para facilitar a entrega, para que o entregador abra a porta e entregue o pedido. É um exemplo claro de uma troca feita por uma pequena conveniência, cujo preço acaba sendo dados de pessoas que nunca aceitaram que fossem guardados num lugar que não controlam. Plataformas que pedem esse campo sabem que ele não é dado de pagamento nem de identidade, então o arquivam como "informação de entrega", quando na verdade é uma chave de uma casa.

O momento também merece atenção: o vazamento ocorreu na manhã de 5 de dezembro e a empresa soube por volta de 7 de dezembro. Dois dias inteiros antes de bloquear o caminho de acesso. Não é necessariamente negligência, porque a detecção depende do que os sistemas de monitoramento veem, mas explica por que o volume de dados expostos é maior em incidentes descobertos por acaso ou por reclamação externa do que por alerta interno.

Em termos de dano real, a parte mais perigosa deste vazamento não é o e-mail nem a data de nascimento, mas a combinação de dados de identidade, endereço de casa, código de entrada e conta de reembolso. Essa combinação basta para montar uma ligação convincente, pedir reembolso para uma conta que a vítima não possui, ou aparecer a um vizinho como alguém que conhece o código da porta.

Na resposta, a primeira coisa que uma pessoa afetada deveria fazer é trocar o código de entrada compartilhado se possível, avisar a administração do prédio se não for, trocar a senha da Lotte e de qualquer outra conta que use a mesma, acompanhar qualquer pedido de reembolso ou envio em seu nome, e desconfiar de mensagens que peçam confirmação de dados de pagamento nas próximas semanas.

A pergunta que se repete nos incidentes coreanos e em outros continua: como registros desse tamanho são lidos por "chamadas anômalas"? A resposta usual é que uma interface interna confiou na origem sem verificá-la o suficiente, e que o monitoramento olhava o número de requisições e não a forma delas. A investigação completa das interfaces anunciada pela empresa aponta para essa mesma possibilidade.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
