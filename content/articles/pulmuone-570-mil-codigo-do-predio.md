---
title: "Pulmuone relata 570 mil afetados dois dias depois da Lotte On: o código de entrada do prédio não é um dado, é um segredo que nunca deveria ser guardado"
date: "2026-12-12"
category: "Vazamentos de dados"
slug: "pulmuone-570-mil-codigo-do-predio"
summary: "A empresa de alimentos sul-coreana Pulmuone informou que os dados de cerca de 570 mil pessoas podem ter sido expostos, incluindo 162 mil clientes registrados, 14 mil pessoas que receberam presentes por seu serviço de brindes e 393 mil membros inativos."
cover: "/assets/covers/pulmuone-570-mil-codigo-do-predio.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A empresa de alimentos sul-coreana Pulmuone informou que os dados de cerca de 570 mil pessoas podem ter sido expostos, incluindo 162 mil clientes registrados, 14 mil pessoas que receberam presentes por seu serviço de brindes e 393 mil membros inativos. A companhia disse que um invasor externo chegou ao sistema por volta das 20h32 de 9 de dezembro e consultou dados de clientes sem autorização, segundo a SBS e o Financial News.

A lista publicada pela empresa cobre nove tipos de dados: identificadores de usuário, senhas criptografadas, nomes, telefones, e-mails, datas de nascimento, sexo, endereços e senhas compartilhadas de entrada do prédio. A Pulmuone anunciou o incidente em um aviso assinado pelo diretor-presidente Lee Woo-bong no site da Shop Pulmuone e enviou mensagens de texto individuais, dizendo que listou todos os campos que poderiam ter sido expostos porque não consegue determinar exatamente o que vazou para cada cliente.

É o segundo incidente do tipo em três dias. Dois dias antes a Lotte On relatou um vazamento que afetou 7,14 milhões de membros, e o mesmo campo, a senha compartilhada de entrada, estava naquela lista. O mesmo campo aparecer em duas grandes empresas não é coincidência, mas sinal de uma prática comum no comércio eletrônico sul-coreano: o código da porta do prédio é pedido para facilitar a entrega, para que o entregador abra a entrada e leve o pedido até a porta em vez de deixá-lo na rua.

A pergunta técnica diante da qual vale parar é por que as senhas são guardadas "criptografadas" enquanto o código de entrada fica em forma legível. A resposta é que a empresa sabe proteger um segredo que nunca precisa ler, então guarda a senha de forma irreversível. O código de entrada é inútil se o entregador não puder lê-lo, então precisa ser guardado de forma legível, o que transforma cada backup e cada vazamento em exposição direta de um segredo físico.

Esse é o ponto central: alguns dados só se protegem não sendo coletados. O código de entrada pode ser criptografado, mas criptografia significa que existe uma chave em algum lugar, e quem chega ao sistema e à chave lê o código como o entregador. Pode receber hash, mas o hash impede a leitura e destrói sua função. O campo em si é o defeito, não a forma de guardá-lo.

Isso torna a decisão de gestão clara e mais difícil do que parece: as plataformas precisam redesenhar o caminho de entrega para não precisar do código de entrada, com entrega no portão, uma ligação na chegada, armários de encomenda ou um código temporário de uso único que o cliente emite para um envio específico em vez de um código permanente que pertence ao prédio inteiro. Qualquer solução que aceite guardar o código permanente no banco de dados da plataforma reproduz o mesmo problema.

Aqui importa quem está realmente exposto. O primeiro é o titular da conta: nome, telefone, endereço, talvez e-mail. O segundo grupo, mais amplo, é todo mundo que mora no mesmo prédio, porque um código de entrada compartilhado não pertence a quem fez o pedido. Uma empresa que coletou o código "para facilitar a entrega" espalhou o risco para pessoas que nunca se cadastraram nela nem aceitaram nada, e esse dano não aparece na contagem de afetados para quem a empresa manda mensagens.

A escala do problema aparece num pequeno detalhe do anúncio: a empresa disse que listou todos os campos possíveis porque não consegue determinar o que vazou para cada cliente. Isso significa que mantém registros que não lhe permitem saber o que foi realmente lido, uma fragilidade de registro não menos importante que o vazamento. Uma organização que sabe o que guarda mas não quem leu o quê não consegue dizer às pessoas contra o que se proteger, então entrega uma lista completa para elas se virarem.

O dano prático não para no roubo direto. Quem tem um endereço residencial e o código de entrada sabe como chegar à porta do apartamento, e sabe quando uma encomenda está a caminho se os dados do pedido também estiverem expostos. Com o nome e o telefone do morador, dá para montar uma ligação convincente na porta ou por telefone. É isso que torna esses dados mais perigosos que um e-mail roubado, mesmo que o primeiro pareça "um dado pequeno" e o segundo "um dado sensível".

O que se exige do regulador sul-coreano, depois de dois incidentes idênticos em três dias, não são campanhas de conscientização nem multa a uma empresa, mas uma regra clara: um código de entrada compartilhado não é dado pessoal coletado com consentimento, é um segredo físico de um grupo de moradores e não deveria ser guardado em sistemas de comércio eletrônico. Regras assim já existem em outros campos com segredos de acesso físico, e não há razão para isentar as compras.

Para uma pessoa afetada os primeiros passos são práticos: trocar o código do prédio se possível, avisar a administração se não for, trocar a senha da conta de compras e de qualquer outra conta que use a mesma, acompanhar qualquer envio ou pedido de reembolso em seu nome e desconfiar de mensagens que citem os detalhes do pedido e peçam confirmação de dados. Acima de tudo, deveria saber que o campo "código de entrada" do perfil é o que deve ser apagado, não apenas atualizado.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
