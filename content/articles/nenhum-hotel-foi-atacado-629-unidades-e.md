---
title: "Nenhum hotel foi atacado: 629 unidades e 210 empresas numa única falha de um fornecedor de formulários de reserva"
date: "2026-12-25"
category: "Vazamentos de dados"
slug: "nenhum-hotel-foi-atacado-629-unidades-e"
summary: "A empresa japonesa Activalues, que opera os formulários de reserva e de contacto usados pelos hotéis, anunciou a 8 de dezembro e atualizou o seu aviso a 23 de dezembro que foi confirmado um acesso não autorizado a 5 de dezembro a uma função que mostra os resultados dos pedidos no seu serviço talkappi, e que o impacto chegou a 210 empresas e 629 unidades, segundo o lainyzine a 25 de dezembro e o aviso oficial da…"
cover: "/assets/covers/nenhum-hotel-foi-atacado-629-unidades-e.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A empresa japonesa Activalues, que opera os formulários de reserva e de contacto usados pelos hotéis, anunciou a 8 de dezembro e atualizou o seu aviso a 23 de dezembro que foi confirmado um acesso não autorizado a 5 de dezembro a uma função que mostra os resultados dos pedidos no seu serviço talkappi, e que o impacto chegou a 210 empresas e 629 unidades, segundo o lainyzine a 25 de dezembro e o aviso oficial da Toyoko Inn de 17 de dezembro. A empresa disse que não foi confirmada intrusão no servidor nem acesso ao painel de administração ou aos seus outros serviços, e que a falha que permitia mostrar os dados dos pedidos foi corrigida.

A informação que pode ter sido exposta é o que o hóspede escreve no formulário: nome, telefone, email, morada e o resto das respostas, e algumas unidades acrescentaram campos sensíveis, com a JR West Hotels a indicar que um identificador de membro e o identificador de um cartão de transporte registado nessa adesão podem estar incluídos, e a Kyoritsu Maintenance a indicar informação sobre alergias alimentares. Algumas unidades publicaram números parciais: 16.766 casos na Kyoritsu, 1.303 no Tokyo Dome Hotel, 489 em três hotéis Miyako e até 67.916 na Orix em 15 unidades, enquanto outras não publicaram número. A Activalues disse que a 23 de dezembro não tinha confirmado que um terceiro obtivesse ou armazenasse a informação mas não podia excluir uma fuga, que apresentou um relatório preliminar à Comissão de Proteção da Informação Pessoal a 7 de dezembro, e que desativou as ligações afetadas, reforçou a separação de dados e acrescentou bloqueio automático.

A ideia que merece uma pausa é que o hóspede não escolheu este fornecedor nem sabe o seu nome, e mesmo assim ficou exposto por causa dele. A pergunta que todo o hóspede faz é a errada: fiquei num hotel que foi atacado? A pergunta certa: usei um formulário gerido por um fornecedor partilhado por centenas de hotéis? A diferença entre as duas é a diferença entre um incidente e uma cadeia de abastecimento.

A condição técnica aqui é concreta e precisa: a falha não estava no servidor nem na rede mas numa função que mostra resultados de pedidos, ou seja na lógica de autorização dentro da aplicação. O erro comum que produz este tipo de incidente é uma aplicação que mostra um registo com base num identificador que o utilizador envia em vez de verificar primeiro que o registo lhe pertence. O atacante não precisa de palavra-passe nem de software malicioso, apenas de mudar um número no pedido e ver o registo de outra pessoa.

Quem está realmente exposto? O hóspede que usou um dos formulários no período indicado, e o que mais importa não é o seu nome mas o conteúdo das suas respostas: uma alergia alimentar, uma necessidade especial, um número de cartão de transporte registado numa adesão ou uma morada. Não são dados de marketing mas detalhes usados numa mensagem convincente: somos o hotel, precisamos de confirmar a sua reserva. Quem pensa estar exposto e não está? Quem reservou diretamente num hotel que não usa este fornecedor, ou pagou em dinheiro à chegada e nunca preencheu um formulário online: o incidente está nos formulários, não em todo o sistema de reservas.

Um detalhe nos avisos merece atenção: os períodos diferem entre unidades, algumas começando em abril de 2026 e outras em julho de 2023. Isso significa que os dados acumulados no formulário não foram limpos depois de terminado o propósito e continuaram a poder ser mostrados durante anos. A lição vai além do incidente: um formulário que recolhe respostas livres torna-se um arquivo se não for apagado, e um arquivo cresce e torna-se mais perigoso com a idade.

A decisão que um responsável de um grupo hoteleiro ou de uma empresa operadora deve tomar resume-se a quatro pontos. Primeiro, inventariar os fornecedores por onde passam dados dos hóspedes: a pergunta não é com quantos fornecedores lidamos mas que fornecedor vê realmente os dados. Segundo, reduzir campos em cada formulário, porque cada campo livre é um lugar onde o hóspede põe o que não querias: uma alergia, um número de cartão, uma morada. Terceiro, testar a autorização ao nível do registo e não da página, confirmando que um utilizador não vê o registo de outro mudando um identificador. Quarto, apagar as respostas depois de terminado o propósito, porque os dados que não guardas não se podem expor.

Para o hóspede há uma decisão simples: não ponhas num formulário de hotel o que a tua estadia não exige, não ponhas um número de cartão nem uma fotografia de um documento num campo de notas, e considera-o exposto no momento em que o envias. Uma mensagem a pedir para confirmares os teus dados depois deste incidente responde-se ligando ao hotel no número do seu site oficial, não respondendo.

Fica um ponto sobre a divulgação: a empresa disse que não tinha confirmado que um terceiro obtivesse os dados, o que é verdadeiro e ao mesmo tempo limitado, porque a ausência de prova de que foram levados não prova que não foram, e um incidente anunciado assim deixa o hóspede à espera. Anunciar desta forma é juridicamente correto, mas a honestidade exige dizer ao hóspede o que fazer agora, não apenas o que não está confirmado.

O que não sabemos: se alguém leu realmente os dados, quantos hóspedes foram afetados no total, se os restantes hotéis publicarão os seus números, e quem entrou e porquê. Mais importante: se a falha existia muito antes de 5 de dezembro, porque os períodos indicados apontam para dados antigos que estavam a poder ser mostrados.

### Artigos relacionados

Emirados: o prazo dos SMS termina a 31 de dezembro, e o falsificador do remetente trabalhava a partir de um intermediário, não da rede

Um banco americano diz que atacantes roubaram números de seguro social de clientes após se passarem por funcionários e depois exigiram dinheiro

Munich Re restabelece seus sistemas por etapas após ciberataques a várias empresas do grupo, e a promotoria alemã abre inquérito criminal
