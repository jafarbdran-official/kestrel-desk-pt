---
title: "Electrolux: um script malicioso esteve três meses e meio ativo, e a empresa descobriu-o no dia de Natal"
date: "2026-12-27"
category: "Vazamentos de dados"
slug: "electrolux-australia-checkout-skimming"
summary: "A sueca Electrolux, fabricante de eletrodomésticos, disse no domingo 27 de dezembro que cerca de 18 mil clientes podem ter sido afetados por um ciberataque que roubou os seus dados, incluindo dados de cartões de pagamento, em cinco das suas lojas online na Austrália, segundo a Reuters e a agência australiana AAP."
cover: "/assets/covers/electrolux-australia-checkout-skimming.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A empresa disse num comunicado que investiga um incidente «com um script malicioso» colocado sem autorização «usando um acesso detido por um dos nossos fornecedores», que o script redirecionava clientes para um formulário não autorizado que pedia nome, e-mail e morada postal, telefone e dados de cartão, e que os dados podem ter sido «recolhidos fraudulentamente pelo terceiro malicioso» entre 1 de setembro e 25 de dezembro.

A empresa disse que resolveu o problema, que afetou sobretudo lojas de peças e acessórios, no sábado, que as lojas funcionam desde então incluindo o pagamento, que acrescentou medidas de segurança e aumentou a vigilância, que começará a contactar os clientes que possam estar afetados assim que tiver clareza sobre os contactos, e aconselhou-os a verificar os extratos dos cartões e a falar com os bancos sobre qualquer operação suspeita.

O número mais importante não é 18 mil mas a duração: de 1 de setembro a 25 de dezembro. O script esteve ativo cerca de três meses e meio, atravessou uma época de compras completa e só foi descoberto no dia de Natal, um dia em que as equipas trabalham com menos gente. Isso leva à pergunta que qualquer responsável deve fazer: o que estava a vigiar o pagamento todo esse tempo?

A condição técnica aqui não é uma falha do software da loja mas da relação com um fornecedor. O comunicado diz que o script foi colocado usando um acesso detido por uma empresa fornecedora, ou seja, a porta não foi arrombada de fora, foi aberta de dentro da cadeia de fornecimento. Esse acesso não aparece em registos de inícios de sessão estranhos, porque é um início legítimo com uma conta legítima, e não aparece na verificação da firewall, porque não é um ataque à firewall. Aparece só se alguém vigiar o que se carrega na página de pagamento, não quem entra na rede.

O que torna o caso mais grave do que o seu tamanho é que o script não roubou uma base de dados, intercetou o que o cliente escrevia nesse momento. A diferença importa: uma base rouba-se uma vez e fecha-se a porta, enquanto um formulário falso continua a funcionar enquanto alguém escreve nele, recolhendo cartão após cartão.

Quem está realmente exposto? Quem comprou numa das cinco lojas e pagou com cartão nesse período, muito provavelmente um cliente à procura de uma peça para um aparelho antigo, alguém que chega à loja por uma pesquisa e não por publicidade, que pode nunca ter comprado à empresa e não voltará. Quem pensa estar exposto sem estar? Quem comprou um aparelho Electrolux noutro revendedor, e quem leu «Electrolux» e supôs que toda a empresa global foi afetada, quando o comunicado diz respeito às lojas australianas e ao serviço de peças.

Vale notar que o incidente se situa numa vaga australiana ligada: a Reuters informou que a Kmart e a Aldi comunicaram ataques separados na mesma semana, que o ministério do Interior foi atacado em vários serviços online, e que a Woolworths sofreu ataques no início de dezembro que perturbaram a distribuição e as lojas e a obrigaram a fechar o serviço online. Uma empresa que trata um incidente assim como isolado perde o ponto de que os atacantes testam o mesmo script em muitos sites ao mesmo tempo.

A decisão que um responsável de uma loja online árabe deve tomar resume-se a quatro pontos. Primeiro, vigiar o que se carrega na própria página de pagamento, não apenas quem entra na rede, porque este tipo de ataque trabalha dentro da página. Segundo, limitar o acesso dos fornecedores ao mínimo e revogá-lo no fim do trabalho, porque uma conta antiga de fornecedor ainda ativa é uma porta aberta com nome legítimo. Terceiro, comparar automaticamente cada alteração da página de pagamento com uma cópia de referência, porque um script que redireciona para outro formulário é uma alteração detetável se alguém comparar. Quarto, testar o pagamento de fora com regularidade, ou seja comprar como um cliente e observar para onde vão os dados, porque um teste interno não vê o que o navegador vê. Acresce uma cláusula contratual com cada fornecedor: quem detém acesso, a que parte, quando é revogado e quem suporta o custo de um incidente se o seu acesso for usado, porque uma empresa que não sabe quem abre a sua porta não a pode fechar.

Para o cliente, os passos concretos são: ver o extrato dos últimos quatro meses à procura de uma operação que não reconhece, avisar o banco de imediato, pedir um cartão novo se pagou numa destas lojas nesse período, e desconfiar de uma mensagem que cite detalhes de uma encomenda antiga, porque quem recolheu o cartão recolheu com ele o nome, a morada e o telefone.

O que ainda não sabemos: quantos dos 18 mil pagaram realmente, se os dados foram publicados ou continuam com o atacante, que fornecedor detinha esse acesso e se lhe foi dito que a sua conta foi usada. A empresa diz que a investigação continua.
