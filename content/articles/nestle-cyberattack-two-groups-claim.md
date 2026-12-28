---
title: "Nestlé investiga um possível incidente de cibersegurança depois de dois grupos de extorsão alegarem ter roubado dados"
date: "2026-12-10"
category: "Ransomware"
slug: "nestle-cyberattack-two-groups-claim"
summary: "A empresa suíça de alimentação e bebidas Nestlé diz estar a investigar «indícios de um incidente de cibersegurança» depois de dois grupos de extorsão online terem alegado que invadiram os seus sistemas e roubaram dados. A BleepingComputer e a SecurityWeek noticiaram a 8 de dezembro que a empresa não confirmou o roubo de dados nem explicou como o incidente aconteceu."
cover: "/assets/covers/nestle-cyberattack-two-groups-claim.webp"
tags: ["Tecnologia", "Ransomware"]
---

A empresa suíça de alimentação e bebidas Nestlé diz estar a investigar «indícios de um incidente de cibersegurança» depois de dois grupos de extorsão online terem alegado que invadiram os seus sistemas e roubaram dados. A BleepingComputer e a SecurityWeek noticiaram a 8 de dezembro que a empresa não confirmou o roubo de dados nem explicou como o incidente aconteceu. Tudo o que se segue e que vem dos dois grupos é uma alegação que a empresa não confirmou.

### O que disse a empresa

Um porta-voz da Nestlé disse à BleepingComputer: «A Nestlé está atualmente a investigar indícios de um incidente de cibersegurança. Recorremos a especialistas externos em cibersegurança para trabalharem com as nossas equipas na avaliação da sua natureza e alcance.» Acrescentou: «Nesta fase, não identificámos qualquer impacto nas nossas operações, que continuam normalmente.» A SecurityWeek cita a empresa a dizer que tomará as medidas adequadas à medida que a investigação avançar.

### O primeiro grupo: Emperador

Na noite de domingo, 6 de dezembro, um grupo que se autodenomina Emperador listou a empresa no seu site de extorsão, publicou 218,4 KB do que diz serem dados roubados e exigiu um resgate de 80 milhões de dólares. O grupo afirma ter roubado 51 GB em cerca de 360 mil ficheiros, incluindo registos do Microsoft Entra ID (antigo Azure Active Directory), fotografias de cartões de identificação de funcionários, registos de pagamentos, informação financeira, dados pessoais de clientes e dados de vagas no SAP. A SecurityWeek acrescenta que o grupo quer o pagamento em bitcoins ou monero, dá à empresa até 26 de dezembro antes de divulgar os dados, e fala de mais de 138 mil fotografias de identificação e de dados sobre prestações sociais e o sistema de pagamentos NestPay.

### O segundo grupo: The Cabal

Na segunda-feira, outro grupo conhecido como The Cabal também afirmou ter invadido a Nestlé e publicou um arquivo comprimido de 62 MB que, segundo diz, contém 987 400 registos do diretório Entra ID da empresa. Segundo a BleepingComputer, a Emperador apresentou um número quase idêntico: 987 909 registos.

O site diz que analisou amostras de dados dos dois grupos e confirmou que contêm registos de utilizador do Entra ID coincidentes, com identificadores de conta, nomes, endereços de e-mail, cargos e departamentos idênticos, abrangendo tanto contas internas de funcionários como contas convidadas externas. O conjunto da The Cabal tem informação adicional como localizações de escritórios, números de telefone, nomes de empresas e estado da conta. A Emperador publicou também registos internos datados de 8 de outubro de 2026 que parecem vir da infraestrutura de processamento de pagamentos NestPay, mas a BleepingComputer diz que os registos que analisou não contêm dados pessoais de clientes nem números de cartão. Ambos os grupos ameaçaram divulgar mais dados.

A SecurityWeek acrescenta que um site francês, Cyberattaque, obteve uma amostra da Emperador e confirmou a presença de contas Microsoft de funcionários e convidados da Nestlé, informação pessoal, identificadores e menções à Amazon Web Services, a serviços internos e ao fornecedor de pagamentos Adyen.

### Os dois grupos estão ligados?

A BleepingComputer diz que os registos coincidentes e as contagens quase idênticas sugerem a mesma fonte, mas não é claro se os grupos estão ligados, se obtiveram os dados de um terceiro comum ou se invadiram a Nestlé separadamente. A SecurityWeek sugere que partilham um intermediário de acesso inicial, têm afiliados sobrepostos ou que um está a republicar os dados do outro. São estimativas desses meios, não factos confirmados.

Segundo a BleepingComputer, a The Cabal é um grupo de extorsão por roubo de dados relativamente recente que na semana passada reivindicou uma intrusão na DoorDash assistida por IA e publicou uma amostra de 6,9 milhões de registos de consumidores. O Have I Been Pwned analisou depois um conjunto maior alegadamente roubado nessa intrusão e encontrou cerca de 274 milhões de endereços de e-mail únicos.

### A que estar atento

Estas são recomendações gerais minhas. Registos de diretório com nomes, e-mails, cargos e departamentos servem para phishing dirigido contra o pessoal e os fornecedores da empresa, por isso é provável que aumentem as mensagens falsas em nome dos recursos humanos ou do apoio informático. Convidados e parceiros com contas de convidado na Nestlé devem desconfiar de qualquer mensagem que peça uma palavra-passe ou um código de acesso, e abrir os sistemas apenas através de ligações oficiais.

### A minha opinião

Esta é a minha opinião pessoal. O que chama a atenção não é o número, mas a coincidência entre dois grupos diferentes nos mesmos registos de diretório, o que sugere que os dados passam por mais do que uma parte antes de serem publicados. A exigência de 80 milhões de dólares é um valor inicial de extorsão e não diz nada sobre o dano real. A Nestlé não confirmou que algo tenha sido roubado, e o que os grupos publicaram pode ser inteiramente um diretório de utilizadores, não sistemas de produção ou de pagamentos. Aguardo que a empresa diga de onde vêm os dados antes de julgar a dimensão do incidente.

Tradução automática do original árabe; não revista por um editor humano. A edição árabe é a versão de referência.
