---
title: "Bunnings e setenta mil registos: dois incidentes, dois sistemas e uma só causa raiz"
date: "2026-12-19"
category: "Vazamentos de dados"
slug: "bunnings-e-setenta-mil-registos-dois-incidentes-dois"
summary: "A 18 de dezembro, a cadeia retalhista Bunnings publicou uma página de orientação para clientes e fornecedores dizendo que, a 9 de dezembro, identificou acesso não autorizado aos registos de cerca de setenta mil clientes e fornecedores, que o acesso veio através de uma vulnerabilidade de sistema que afetava contas nos seus sites da Austrália e da Nova Zelândia, nas aplicações Retail e PowerPass e em sistemas…"
cover: "/assets/covers/bunnings-e-setenta-mil-registos-dois-incidentes-dois.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A 18 de dezembro, a cadeia retalhista Bunnings publicou uma página de orientação para clientes e fornecedores dizendo que, a 9 de dezembro, identificou acesso não autorizado aos registos de cerca de setenta mil clientes e fornecedores, que o acesso veio através de uma vulnerabilidade de sistema que afetava contas nos seus sites da Austrália e da Nova Zelândia, nas aplicações Retail e PowerPass e em sistemas limitados de fornecedores, segundo o site neozelandês Stuff, que o noticiou no dia anterior.

A frase em que vale a pena parar não é o número mas o que vem a seguir: a empresa disse que a sua investigação identificou depois «acesso não autorizado adicional a informação de clientes nas nossas plataformas de comércio eletrónico», ou seja os sites, as aplicações e o Bunnings Marketplace, e que os dois incidentes «envolvem sistemas diferentes mas estão ligados pela mesma causa raiz». É uma formulação precisa e deve ser lida devagar, porque significa que o que foi atingido não foi uma aplicação mas algo partilhado entre duas.

A diferença entre os dois incidentes não é um detalhe administrativo. O primeiro diz respeito a registos de contas; o segundo a informação de clientes em plataformas que processam encomendas. O primeiro tem um número publicado; o segundo não tem nenhum na declaração. Quem lê a história como «setenta mil registos» lê metade do incidente, porque a outra metade diz respeito a pessoas que compraram mesmo algo, e o seu número não foi divulgado.

A empresa disse que o que foi acedido foram nomes, moradas, endereços de correio eletrónico, telefones e informação de encomendas, e que o que não foi acedido foram palavras-passe, datas de nascimento e dados de cartões. Essa frase é tecnicamente verdadeira e praticamente enganadora se for lida como tranquilidade. Quem tem o seu nome, morada, correio e telefone e sabe o que comprou e quando tem tudo o que precisa para uma mensagem de phishing convincente, porque uma mensagem convincente não precisa da sua palavra-passe; precisa de parecer que veio de uma loja que conhece.

É por isso que a parte mais importante da declaração parece administrativa: a Bunnings nomeou os domínios oficiais de onde sai o seu correio e pediu aos clientes que reencaminhem mensagens suspeitas para um endereço de verificação dedicado. Essa medida é uma admissão implícita de que o risco seguinte não é dinheiro retirado de um cartão mas a imitação do retalhista. Uma empresa que sabe que os seus dados saíram sabe que o primeiro uso será em seu próprio nome.

A condição técnica que tornou os dois incidentes possíveis é o acesso à camada de contas. A vulnerabilidade, tal como a empresa a descreveu, afetava «contas» em vários sites e aplicações, não uma página de um site. Daí vem a frase «mesma causa raiz»: o sistema que decide quem entra e quem vê o quê é o sistema partilhado, e quando é atingido, é atingida toda a interface que dele depende, mesmo que o cliente veja sites separados.

A decisão de que um responsável de segurança numa empresa de comércio eletrónico precisa não é corrigir a página afetada. A correção resolve o primeiro incidente e deixa a segunda pergunta: que coisa partilhada permitiu que uma só falha abrisse dois sistemas? A resposta é geralmente uma de três: uma camada central de autenticação, um serviço de integração entre sistemas ou uma conta de serviço com autoridade sobre ambos. Cada uma exige uma ação diferente, e nenhuma se encontra a ler código em vez de inventariar ligações.

A segunda decisão é a contenção. A empresa disse que «restringiu o acesso a alguns sistemas, dando prioridade à segurança sobre a disponibilidade do serviço», e que aumentou a monitorização e reviu o acesso aos sistemas. Essa frase deve ser lida como indicador do tamanho do que não foi divulgado: restringir o acesso a sistemas internos em plena época de compras tem um custo operacional, e uma empresa só o assume quando julga o risco maior.

A terceira decisão é a notificação. A empresa disse que informou os reguladores na Austrália e na Nova Zelândia e contactou os afetados. Essa é a parte que mais importa a um cliente, mais do que a declaração: se chegou uma mensagem ou não. Quem não recebeu uma mensagem não está necessariamente fora do incidente; pode estar na segunda metade que não tem número.

Um contexto regional faz deste incidente parte de um padrão. Segundo a Stuff, a Woolworths tinha confirmado que os seus serviços de compras online não voltariam antes do ano novo, e tinha obtido na Austrália uma ordem judicial urgente depois de alegações de que dados roubados de milhões de clientes tinham sido publicados online, alegações que a empresa disse não estarem verificadas. O site acrescentou que a SkyCity e a Crown Law tratavam incidentes separados, e que o Centro Nacional de Cibersegurança da Nova Zelândia reportou cerca de 1 700 incidentes entre julho e setembro, cerca de 600 mais do que no trimestre anterior.

Esse último número é o mais importante de todo o contexto. Uma empresa reporta setenta mil, outra espera por um tribunal e um centro nacional diz que os incidentes reportados quase duplicaram num só trimestre: o que aparece nas notícias é parte de um movimento mais amplo. Quem segue um incidente lê um caso; quem segue números nacionais lê uma tendência.

O grupo que pensa estar fora da contagem é o fornecedor. A declaração da Bunnings menciona explicitamente «sistemas limitados de fornecedores», o que significa que uma pequena empresa que vende ao retalhista pode estar entre os registos sem o saber, e os seus dados comerciais podem fazer parte do incidente. Os fornecedores não costumam ser avisados como os clientes, porque o aviso ao consumidor é regulado por lei enquanto o aviso a uma empresa depende do contrato.

O momento merece uma pausa. O anúncio chegou nove dias depois da primeira deteção, a meio de dezembro, no pico da época de compras. O momento não é um detalhe jornalístico: uma empresa que anuncia no pico da época sabe que o anúncio em si lhe custa dinheiro, e que adiá-lo para janeiro seria mais barato. Escolher anunciar agora, enquanto restringe o acesso a sistemas internos, é a parte que merece ser registada a seu favor.

O que continua desconhecido deve ser dito: a quantas pessoas o segundo incidente chegou, se os dados de fornecedores saíram mesmo, quem está por trás da falha e se foi exploração automatizada ampla ou um ataque dirigido. O que está estabelecido é setenta mil registos num primeiro incidente, um segundo incidente sem número, uma só causa raiz que os liga, medidas de contenção no pico da época, e uma declaração que dá aos clientes o que realmente precisam: como saber que uma mensagem que chega em nome do retalhista não é dele.

Mais neste site: a Quest Diagnostics e 2,45 milhões, a campanha iraniana contra especialistas e as 22 falhas da CISA.

Também em árabe: النسخة العربية · e em inglês: English version.
