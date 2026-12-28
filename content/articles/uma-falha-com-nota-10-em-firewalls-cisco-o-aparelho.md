---
title: "Uma falha com nota 10 em firewalls Cisco: o aparelho que guarda a porta é a porta"
date: "2026-12-18"
category: "Vulnerabilidades"
slug: "uma-falha-com-nota-10-em-firewalls-cisco-o-aparelho"
summary: "A 16 de dezembro a Cisco emitiu um aviso de segurança dizendo que atacantes exploraram uma falha crítica nos seus aparelhos Secure Firewall, tanto na linha ASA como na FTD, seguida como CVE-2026-131524 e com nota 10 em 10, segundo a SecurityWeek."
cover: "/assets/covers/uma-falha-com-nota-10-em-firewalls-cisco-o-aparelho.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A 16 de dezembro a Cisco emitiu um aviso de segurança dizendo que atacantes exploraram uma falha crítica nos seus aparelhos Secure Firewall, tanto na linha ASA como na FTD, seguida como CVE-2026-131524 e com nota 10 em 10, segundo a SecurityWeek. A empresa disse que a causa é o tratamento inadequado de um buffer interno, e que um pedido HTTP construído pode derrubar o aparelho ou executar código com privilégios de root.

O que distingue esta falha de centenas de semelhantes não é a nota mas a posição. O aparelho afetado é o mesmo que termina as ligações VPN, a porta por onde os funcionários passam para chegar à rede interna. Quando a falha está no serviço VPN desse aparelho, o atacante não precisa de procurar um caminho para dentro; está de pé no limiar que todos construíram para poder entrar.

A empresa definiu a exposição de forma estreita, e isso merece atenção: apenas aparelhos numa versão vulnerável com certas configurações ativas, nomeadamente VPN de acesso remoto IKEv2 com serviços de cliente, ou a função SSL VPN. Disse que não há forma de contornar sem aplicar a correção. Isso significa que a primeira tarefa não é corrigir mas inventariar: o nosso aparelho oferece este serviço? Muitas organizações compram um firewall com funções que nunca usam, e não sabem quais estão ativas até alguém perguntar.

A Cisco disse no aviso que a sua equipa de resposta a incidentes de segurança de produto «soube de exploração ativa desta vulnerabilidade» em novembro de 2026. O intervalo entre a data em que soube e a data em que anunciou é de um mês inteiro, e esse intervalo merece ser lido em vez de ultrapassado. A empresa não disse quem está por trás do ataque, quantas organizações foram atingidas nem quando começaram as intrusões. Um leitor deve entender que o silêncio sobre esses detalhes num aviso técnico não é um descuido; é parte de um aviso técnico.

A CISA acrescentou a falha ao catálogo de vulnerabilidades exploradas conhecidas no mesmo dia e ordenou às agências federais que corrigissem antes de 19 de dezembro, com «triagem forense», ou seja uma verificação de se um atacante entrou mesmo antes da correção. A diferença entre corrigir e verificar é a diferença entre fechar a porta e saber quem passou por ela, e a nova diretiva norte-americana exige agora as duas.

A falha foi corrigida em setembro, nas versões ASA 9.16.4.103, 9.18.4.94, 9.20.4.49, 9.22.3.26, 9.23.1.47 e 9.24.1.26, e nas versões FTD de 7.0.10 a 10.1.0. A Cisco disse que o aparelho Firewall Management Center não é afetado. Aqui aparece o erro prático mais comum: uma organização corrigiu em setembro, sentiu que estava feito, e depois chegou a exploração em novembro. A correção de dois meses antes não foi o erro; a sensação de que resolvia o assunto foi.

A parte mais perigosa do aviso é a que poucos leem: as versões de endurecimento de setembro não protegem contra outras quatro falhas encontradas por investigadores da Armadin e da WatchTowr, que afetam aparelhos com SSL VPN ativo e um grupo de túnel configurado com autenticação interativa. A primeira permite obter uma ligação SSL VPN e ligar-se sem autenticação, CVE-2026-131525. A segunda permite sequestrar a tentativa de início de sessão em curso de outro utilizador e ligar-se sem palavra-passe, CVE-2026-131527. A terceira permite cancelar o início de sessão de outro utilizador, CVE-2026-131526. A quarta permite sequestrar uma sessão VPN pendente de outro utilizador, CVE-2026-131529.

Essas quatro significam que um aparelho com uma falha de execução de código tem também falhas de contorno de autenticação na mesma porta. A segunda é a pior no uso prático, porque não precisa de palavra-passe nem segredo, só de esperar que um funcionário comece a iniciar sessão e ficar com a tentativa. O resultado é que corrigir para a versão de setembro deixa uma organização a dizer a si mesma que está protegida quando não está.

A empresa emitiu correções para essas quatro em ASA 9.20.4.54, 9.22.3.50 e 9.24.10.3, e hotfixes para FTD numerados 7.4.12-HZ-3, 7.6.10-ES-1, 10.1.1-F-2 e 10.1.1-E-1, e disse que também corrigiu o serviço na nuvem Secure Access e que não tem conhecimento de exploração de nenhuma delas. A Heise notou que ataques visaram uma falha de SSL VPN em firewalls Cisco por volta de outubro, o que liga esta cadeia no tempo.

A decisão de um responsável de rede cabe em cinco pontos. Primeiro, não corrigir para a primeira versão corrigida mas para a mais recente, porque a primeira saiu antes de as outras quatro serem encontradas. Segundo, inventariar quem usa mesmo a VPN de acesso remoto, porque uma configuração sem uso pode estar ativa por omissão. Terceiro, examinar o aparelho em vez da falha, à procura de sessões VPN estranhas, contas novas e falhas nos registos de autenticação. Quarto, redefinir cada palavra-passe e conta de serviço que passou por esse aparelho, porque um aparelho com tanta autoridade sabe muito. Quinto, fixar uma data permanente para rever versões, porque falhas de bordo não chegam uma só vez.

O grupo que se julga seguro é provavelmente o mais exposto: a organização que depende de uma só VPN para todo o pessoal remoto e não tem caminho alternativo. Não tem opção de desligar o serviço até corrigir, porque desligar é desligar o trabalho. As empresas com alternativa, como uma passagem de acesso moderna ou uma rota temporária, decidem depressa; as que não têm decidem tarde.

A nota merece uma pausa. Um 10 significa o máximo possível, mas não que cada aparelho esteja exposto, porque a empresa disse que configurações específicas são condição. Esta contradição aparente atravessa todas as falhas deste tipo: o número fala do pior caso, o texto fala de um mais estreito. Um bom leitor lê os dois e pergunta se a sua configuração cai dentro do intervalo, e não responde de memória.

O que continua desconhecido deve ser dito: quem explorou a falha, quantas organizações foram atingidas e se as outras quatro foram usadas em ataques reais. O que está estabelecido é que um firewall com um 10 no seu serviço VPN foi explorado um mês antes do anúncio, que a correção de setembro não bastava, e que o aparelho que guarda a porta era a porta.

Mais neste site: o regresso da ZTE à Síria, a Proteção Avançada da Google e a cifra resistente ao quântico.

Também em árabe: النسخة العربية · e em inglês: English version.
