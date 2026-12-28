---
title: "Dados de crianças em cartões pré-pagos: o processador que ninguém quer nomear"
date: "2026-12-17"
category: "Vazamentos de dados"
slug: "dados-de-criancas-em-cartoes-pre-pagos-o-processador"
summary: "A 12 de dezembro, um processador de cartões externo disse à HyperJar, que emite cartões pré-pagos para menores de 16 anos ligados à conta de um progenitor, que os seus dados de clientes tinham sido comprometidos. A empresa suspendeu pagamentos e transferências com cartão e, a 14 de dezembro, escreveu a todos os clientes. Não disse quantas pessoas estão afetadas nem nomeou o processador comprometido."
cover: "/assets/covers/dados-de-criancas-em-cartoes-pre-pagos-o-processador.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

Os dados em causa, como a empresa confirmou ao The Register e como mostram as cópias do e-mail nos clientes: nomes, moradas postal e eletrónica, telefones e alguns dados de cartão que, segundo o e-mail, incluem o número e a data de validade. A HyperJar diz que não encontrou provas de acesso aos CVV nem aos PIN, e que a data de nascimento da criança não estava entre os dados.

Esse último sossego merece um segundo olhar. O e-mail argumenta que, como a data de nascimento não foi acedida, os dados de uma criança «não podem ser identificados como pertencentes a uma criança». Isso pode valer dentro de alguns sistemas, mas significa pouco quando os dados são o nome de uma criança, a sua morada e um número de cartão emitido num produto feito para crianças. A ligação está na natureza do produto, não num campo de data de nascimento.

### Quanto vale ainda um número de cartão sem CVV

A falta do CVV baixa o risco; não o anula. Um número de cartão com data de validade basta para algumas tentativas sem cartão presente em comerciantes que não exigem o código, e basta para um direcionamento convincente: uma mensagem com o nome e o número, a pedir para «confirmar» mais dados. E como aqui os titulares são crianças, a pessoa realmente visada é o progenitor, que tem a conta e o e-mail.

O lado do dinheiro é distinto do lado dos dados, e essa distinção importa. Os fundos nas contas HyperJar estão numa instituição de moeda eletrónica regulada e não são afetados, diz a empresa, e qualquer pagamento não autorizado é reembolsado na totalidade. Um reembolso não devolve dados que já saíram.

### Como cai um processador

Um processador não é uma só caixa. Atrás dele estão API de comerciantes, painéis administrativos, ficheiros de pagamento em lote movidos por calendário e subprocessadores que executam um elo da cadeia. Cada elo é uma porta, e a maioria nunca recebe a revisão de segurança que a superfície visível ao cliente recebe. Quando um processador é comprometido, o atacante não recebe os dados de um comerciante. Recebe uma tabela que liga o cartão ao comerciante e à data.

O caso espanhol tem também meia boa história. A Redsys disse não ter detetado atividade fraudulenta resultante do incidente, enquanto a imprensa noticiou tentativas de pagamento fraudulento de 200 a 300 milhões de euros detetadas e bloqueadas. Detetar e bloquear é a diferença entre uma fuga gerida e uma que se transforma em perdas diretas.

### Um processador, tudo o que está atrás

O aviso não nomeia o processador, e não há razão técnica para o esconder. Mas o incidente não está sozinho esta semana. A 11 de dezembro, três companhias aéreas revelaram fugas causadas por uma intrusão num prestador de pagamentos partilhado, a APEXX: a Ryanair com cerca de 500 mil clientes, a Jet2 com cerca de 75 mil e a Virgin Atlantic com cerca de 100. Em Espanha, a Redsys, o principal processador de pagamentos do país, revelou um ataque que detetou a 30 de novembro, e a imprensa local apontou cerca de 500 mil cartões, 397 mil nacionais e 103 mil internacionais.

É o padrão. O comerciante endurece a sua própria porta, o processador guarda dados de milhares de comerciantes, e quando um processador cai, caem com ele marcas sem nada em comum. O consumidor recebe então três ou quatro e-mails de desculpa na mesma semana de empresas que não consegue ligar entre si.

### Os dados de menores em concreto

Os dados de menores pesam de outra forma, porque o uso indevido aparece anos depois. Uma criança não vigia um extrato, não lê um relatório de crédito e não nota que o seu nome foi usado para abrir uma conta. O dano aparece quando pede um empréstimo ou uma linha telefónica e encontra um rasto que não criou. É por isso que a linha mais discreta do e-mail, a que diz que a data de nascimento não foi tocada, precisava de uma explicação mais longa e não de uma cláusula.

### Divulgação sem números

A HyperJar disse o que sabia: que campos estavam envolvidos, quais não foram tocados e que serviços restaurou. As transferências e os pagamentos com chip e PIN voltaram; as compras online continuavam suspensas à hora de escrever. Mas não disse quantos clientes, que processador, nem como entrou o atacante. Num incidente com dados de crianças, o silêncio sobre o número não é um detalhe administrativo.

O tempo foi bom para o padrão habitual: dois dias entre o processador informar a HyperJar e a empresa informar os clientes. Mas a velocidade não foi inteiramente escolha da HyperJar; foi marcada pelo processador que a informou. Neste modelo um cliente sabe o que sabe o último elo da cadeia, e é outra razão para insistir nas três perguntas sem resposta.

Para os consumidores, três passos práticos: tratar como hostil qualquer mensagem que peça dados de cartão ou um código, vigiar o extrato nas próximas semanas e substituir o cartão se estiver guardado em comerciantes online. Para as empresas, a pergunta que esta semana inteira impõe é: quem guarda os dados dos nossos clientes em nosso nome, sob que contrato, e que aviso nos chega se for comprometido.

A pergunta mais difícil é estrutural. Um serviço de pagamento que serve centenas de comerciantes transforma um único incidente em acontecimento do setor. Até que as regras de divulgação cheguem a um nível que permita a um cliente saber quem tem o seu cartão, as cartas continuarão a chegar tarde, e com o menor número de números possível.

Mais neste site: as reservas da Frontier no servidor do atacante, a fuga da Pizza Hut Japão e a fuga da CDS Superstores.
