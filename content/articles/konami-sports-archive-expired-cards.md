---
title: "Konami: o número caiu de 390.000 para 36.000, e o arquivo manteve cartões expirados e códigos de segurança"
date: "2026-12-26"
category: "Vazamentos de dados"
slug: "konami-sports-archive-expired-cards"
summary: "A Konami Sports do Japão anunciou em 17 de dezembro um acesso não autorizado à sua antiga loja online e publicou em 23 de dezembro os resultados da investigação, dizendo que o número de clientes afetados é de 36.047 registros em vez dos cerca de 390.000 do primeiro anúncio, e que dados de cartões antigos de 2.774 clientes vazaram em vez dos cerca de 2.800, segundo o aviso publicado no site da empr"
cover: "/assets/covers/konami-sports-archive-expired-cards.webp"
tags: ["Konami", "Japão", "dados de pagamento", "retenção de dados", "phishing", "loja online"]
---

A Konami Sports do Japão anunciou em 17 de dezembro um acesso não autorizado à sua antiga loja online e publicou em 23 de dezembro os resultados da investigação, dizendo que o número de clientes afetados é de 36.047 registros em vez dos cerca de 390.000 do primeiro anúncio, e que dados de cartões antigos de 2.774 clientes vazaram em vez dos cerca de 2.800, segundo o aviso publicado no site da empresa. Já veículos de tecnologia noticiaram em 19 e 21 de dezembro números do anúncio da empresa que chegam a 2,24 milhões de registros de inscrição e 6 milhões de registros de envio, uma divergência que não consegui conciliar a partir dos textos publicados.

A diferença entre os números é a verdadeira notícia, porque mede algo mais importante do que o tamanho do vazamento: quanto a empresa sabia do seu próprio arquivo no primeiro dia. Um primeiro anúncio se apoia numa estimativa máxima, um anúncio final numa contagem, e a distância entre os dois é a distância entre um sistema que não sabe o que contém e um sistema que começou a contar. Aqui o número caiu para um décimo do anunciado primeiro, o que não significa que a notícia estava exagerada, mas que o primeiro número de qualquer incidente é um teto, não uma contagem.

Os dados que a empresa colocou na faixa vazada: nome, data de nascimento, telefone, endereço, e-mail, histórico de compras com identificador de produto, valor e data, e sexo, de clientes inscritos até 15 de abril de 2018, e os dados de cartão vazados são de cartões todos expirados antes do ataque. A empresa disse que os dados estavam num sistema separado do clube desportivo, que não se confirmou invasão ao sistema de sócios, e que deixou de armazenar dados de cartões novos depois de 16 de abril de 2018 ao passar a não reter dados de pagamento.

A condição técnica que tornou o vazamento mais amplo do que o necessário não é uma falha, mas uma decisão de retenção. O sistema manteve dados de cartões expirados, códigos de segurança e registros que remontam a 2003, numa loja que encerrou as atividades em 2023. Dados sem função são dados que nenhum processo operacional protege, porque ninguém os atualiza, vigia ou pergunta por eles, mas continuam legíveis para quem alcança o servidor.

A data pequena no aviso merece uma segunda leitura: a empresa diz que deixou de armazenar dados de cartões novos depois de 16 de abril de 2018. Isso significa que a prática já era considerada inaceitável antes dessa data, e a decisão esperou a mudança de sistema. É um padrão recorrente: a organização conhece a regra, adia aplicá-la até a próxima atualização, e os dados velhos continuam ali porque apagá-los parece perder um arquivo e não eliminar um risco.

Quem está realmente exposto? O cliente que se inscreveu antes de 2018, cujo risco hoje é phishing e falsidade de identidade e não saque, porque os cartões estão expirados. Mas o risco não termina aí: nome, endereço, data de nascimento e data de compra juntos constroem uma mensagem convincente: temos uma encomenda em seu nome, confirme o endereço. Quem acredita estar exposto e não está? O sócio do clube desportivo que se inscreveu depois de 2018, porque a empresa diz que o sistema do clube é separado e não foi atacado, e que não retém cartões novos.

A ideia que merece uma pausa é que dados de pagamento antigos são mais perigosos que os novos neste contexto concreto: um cartão atual é cancelado e reposto em minutos, enquanto um número expirado com código de segurança, data de nascimento e endereço serve para se passar por alguém diante de outra entidade, ou para convencer um atendente de que quem liga é o titular.

Um ponto sobre o que vazou: o que saiu não são cartões usáveis para gastar, mas material com que se constrói confiança falsa. Uma instituição que guarda um arquivo assim não conserva história, conserva uma ferramenta para outro usar depois, e por isso apagar o arquivo é uma decisão de segurança e não administrativa.

A decisão que um responsável de uma empresa árabe com uma loja antiga ou um arquivo de clientes deve tomar resume-se a quatro pontos. Primeiro, decidir o que deve ser apagado, e a pergunta não é se precisamos desses dados mas se eles têm função hoje. Segundo, apagar por completo os dados de pagamento antigos, códigos de segurança incluídos, porque guardar um código de segurança é um erro que não deve repetir-se depois de 2018. Terceiro, desligar os sistemas que já não operam em vez de deixá-los na rede com a desculpa de consultá-los quando for preciso. Quarto, preparar um inventário dos números com antecedência, porque o primeiro anúncio será um teto, e quem tem o inventário anuncia um número correto desde o início e poupa-se uma correção pública.

O que não sabemos por agora: por que divergem os números publicados, se os números maiores correspondem a outra loja do grupo, se os dados vazados foram usados e quem entrou. A empresa disse que a investigação continua e que informou a Comissão de Proteção da Informação Pessoal.

Descrição de capa (estilo 2, sem texto de fonte, apenas o logotipo): um armazém com caixas de papelão com etiquetas de envio antigas e uma única lâmpada pendurada, sem pessoas e sem logotipos. Categoria: Violações de dados. Etiquetas: Konami, Japão, dados de pagamento, retenção de dados, phishing, loja online.
