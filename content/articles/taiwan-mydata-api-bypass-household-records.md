---
title: "Taiwan: uma plataforma governamental de dados teve 458 mil registros de domicílio extraídos por uma interface, não por um servidor invadido"
date: "2026-12-31T15:05:11+03:00"
category: "تسريبات البيانات"
slug: "taiwan-mydata-api-bypass-household-records"
summary: "O Ministério de Assuntos Digitais de Taiwan informou em 29 de dezembro que cerca de 458.986 registros de domicílio, o equivalente a 4,6 por cento dos domicílios do país, podem ter sido baixados ou acessados indevidamente na sua plataforma governamental MyData, que a via usada foi"
cover: "/assets/covers/taiwan-mydata-api-bypass-household-records.webp"
tags: ["Taiwan", "MyData", "dados governamentais", "registro civil", "interface de programação", "verificação de identidade", "inteligência artificial"]
---

O Ministério de Assuntos Digitais de Taiwan informou em 29 de dezembro que cerca de 458.986 registros de domicílio, o equivalente a 4,6 por cento dos domicílios do país, podem ter sido baixados ou acessados indevidamente na sua plataforma governamental MyData, que a via usada foi desativada e que o incidente foi classificado como nível 3 nos termos da lei de gestão de segurança cibernética.

Segundo o ministério, às 16h20 de 16 de dezembro foi detectado um aumento anormal do tráfego na plataforma, uma investigação apontou possível vazamento de dados, o caso foi comunicado à Agência de Segurança Cibernética e ao Yuan Executivo em menos de uma hora, e foram tomadas medidas para bloquear o ataque. Acrescentou que os atacantes usaram ferramentas de inteligência artificial e encaminharam o tráfego por um endereço de internet em San Jose, na Califórnia, para contornar o mecanismo de verificação de identidade, e então obtiveram dados de registro de domicílio e da carteira de identidade nacional por meio de uma interface de programação que liga a base de registro civil do Ministério do Interior à plataforma.

O ponto central destacado pelo ministério é que nem a plataforma nem o sistema de registro civil foram diretamente invadidos, e que o que houve foi abuso da interface entre os dois. Disse que os dados possivelmente vazados se limitam aos campos que um extrato de registro de domicílio contém e não incluem dados financeiros como números de cartão ou de conta, nem telefones, e-mails ou contas de redes sociais.

O MyData é uma plataforma governamental que permite à pessoa consultar e baixar seus próprios dados em poder de órgãos públicos e autorizar seu compartilhamento ao pedir um serviço ou concluir um procedimento, em vez de levar papéis a um balcão. Seu valor central é colocar a chave dos dados da pessoa nas mãos dela. O incidente mostra que a própria chave se tornou o alvo.

A condição técnica aqui não é uma falha da base de dados, mas da camada à frente dela: verificar que quem pede os dados é o seu titular. Quando a interface é protegida por uma checagem automática que pede número de identidade, data de nascimento e nome, vencer essa checagem não exige quebrar a base, apenas responder corretamente milhares de vezes. Ferramentas de inteligência artificial tornam essa repetição rápida e adaptável, e por isso a proteção que bastava há dois anos já não basta hoje.

Daí veio o volume. 458.986 registros em pouco tempo não é trabalho manual, é automação: pedidos consecutivos, cada um parecendo legítimo ao sistema, com a anomalia visível apenas no conjunto. O ministério não detectou por um login suspeito, mas por um salto no volume do serviço. O que salvou a situação foi monitorar a taxa, não monitorar o erro.

Quem está realmente exposto? A cifra anunciada conta domicílios, não pessoas, e a diferença é grande. Um registro de domicílio diz respeito a uma moradia e normalmente abrange seus membros com números de identidade, parentescos e endereço. Extrair o registro de uma família de cinco atinge cinco pessoas, incluindo crianças e pais idosos que nunca usaram a plataforma e não sabem que ela existe. Quem se julga a salvo é quem nunca se cadastrou, enquanto seus dados estavam no sistema porque outra pessoa do domicílio o usava.

O incidente tem ainda uma camada de responsabilização igualmente importante. O Taipei Times citou o chefe da bancada do partido governista exigindo investigação rigorosa, responsabilização dos culpados e atuação judicial rápida, e o secretário-geral da bancada de oposição perguntando onde foram parar os orçamentos anuais de cibersegurança do ministério, observando que o sistema passou por testes de segurança em setembro e de novo em novembro sem que a falha fosse detectada. Parlamentares exigiram compensação aos afetados conforme a lei de proteção de dados pessoais, citando um artigo que fixa os danos.

Essa observação sobre os testes é a mais importante para quem defende. Passar num teste de segurança significa que o teste não encontrou nada, não que o sistema seja seguro. Um teste feito por uma equipe humana contra uma lista de fraquezas conhecidas não simula um atacante automatizado tentando milhares de entradas por hora. O que deve ser medido não é o número de testes, mas se há detecção de comportamento anômalo na fronteira, quem lê o alerta e quanto tempo ele leva para virar decisão.

Até a decisão de notificar foi tomada de um modo que merece explicação. O ministério não enviou mensagens de texto, nem e-mails, nem avisos por aplicativos, e disse expressamente que não o faria, porque os dados vazados não incluem contatos e porque uma onda de notificações se tornaria ela mesma um canal de phishing nas mãos de fraudadores. Em vez disso, criou uma página oficial de consulta num domínio governamental que a pessoa digita por si, informando número de identidade, nome e data de nascimento. Esse é o desenho correto: uma notificação que não pode ser imitada.

O custo é que a carga passou ao indivíduo. Quem não acompanha notícias não saberá, e quem desconfia de links ignorará, o que só é aceitável se a página oficial for conhecida, acessível e anunciada por todos os outros canais disponíveis. O ministério publicou o endereço e pediu cautela ao público, e isso é o mínimo.

A lição vai além de Taiwan: um registro civil sabe onde você mora e com quem, e é o que um Estado guarda de mais valioso sobre você depois do seu número. O incidente não precisou quebrá-lo, apenas perguntar com educação 458.986 vezes. Quem constrói hoje um serviço público sobre uma interface deve tratar a proteção à sua frente como o próprio cofre, e medir o que sai dele, não o que entra.
