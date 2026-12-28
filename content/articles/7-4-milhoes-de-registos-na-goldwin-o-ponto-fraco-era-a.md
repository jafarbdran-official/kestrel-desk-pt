---
title: "7,4 milhões de registos na Goldwin: o ponto fraco era a ponte, não a montra"
date: "2026-12-17"
category: "Segurança corporativa"
slug: "7-4-milhoes-de-registos-na-goldwin-o-ponto-fraco-era-a"
summary: "Tarde a 4 de dezembro, a Goldwin, a empresa japonesa por trás da The North Face, Helly Hansen e Canterbury no Japão, detetou um acesso não autorizado ao seu sistema de comércio eletrónico. Antes do amanhecer de 5 de dezembro cortou o acesso externo e desligou os serviços."
cover: "/assets/covers/7-4-milhoes-de-registos-na-goldwin-o-ponto-fraco-era-a.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

Tarde a 4 de dezembro, a Goldwin, a empresa japonesa por trás da The North Face, Helly Hansen e Canterbury no Japão, detetou um acesso não autorizado ao seu sistema de comércio eletrónico. Antes do amanhecer de 5 de dezembro cortou o acesso externo e desligou os serviços. A 11 de dezembro, investigadores externos concluíram que dados de clientes tinham sido extraídos da base de dados e que parte provavelmente saíra da rede. A 16 de dezembro a empresa publicou o terceiro relatório: até 7.443.198 registos, com o ponto de entrada identificado no sistema que troca dados entre a loja online e os sistemas externos.

### A ponte, não a montra

É a constatação técnica importante, e repete-se de incidente em incidente. A superfície que o cliente vê está geralmente endurecida, com firewall, monitorização e atualizações. A camada de integração que liga a loja ao armazém, ao sistema de sócios, aos pagamentos e às entregas corre atrás com permissões amplas, sem ninguém a olhar e com registos escassos. Um atacante não precisa de arrombar a montra se houver uma porta traseira ligada a ela.

A Goldwin nomeou essa camada como causa: o sistema que gere a troca de dados entre a plataforma de comércio eletrónico e os sistemas externos. Não nomeou uma vulnerabilidade concreta, o que deixa aberta a pergunta da entrada. Credenciais roubadas, uma conta de serviço sem proteção ou uma API sem autenticação adequada cabem na descrição.

### O número não é o número de pessoas

Os dados que podem ter saído: nomes com a leitura em kana, moradas, telefones, e-mails, datas de nascimento, sexo, números de sócio, identificadores de acesso, palavras-passe com hash, datas e valores de encomendas e os últimos quatro dígitos dos cartões de alguns clientes. A empresa diz que números completos de cartão, datas de validade e códigos de segurança não foram afetados.

O alcance é mais amplo do que os compradores atuais. Cobre quem comprou alguma vez, incluindo quem fechou a conta, e cobre dados de moradas de entrega, o que significa que algumas pessoas que nunca se registaram também estão afetadas. O número de 7,44 milhões conta registos, não pessoas, e a empresa diz isso expressamente. A diferença não é cosmética: o número de pessoas decide quem recebe uma carta e quem tem de vigiar uma conta.

### O que continua perigoso sem cartão completo

A ausência de números completos baixa o risco de fraude de pagamento direta, mas não o elimina. Um nome em escrita japonesa com morada exata, data de nascimento e telefone basta para uma personificação convincente no Japão, onde esses campos servem para verificar clientes em bancos e lojas. Acrescente o identificador de acesso e a palavra-passe com hash e o incidente passa a ser também um problema de reutilização de palavras-passe, se o hash for antigo ou sem sal. A empresa não disse qual.

A questão do hash não é um detalhe. Uma palavra-passe com um algoritmo rápido e antigo como MD5 ou SHA-1 cai em horas em hardware moderno, sobretudo se for curta. bcrypt ou Argon2 tornam a quebra cara. A empresa não nomeou o algoritmo, e é exatamente isso que decide se os clientes têm de mudar a palavra-passe em todos os sítios onde a reutilizaram.

### Treze dias offline

A cronologia conta metade da história. Deteção a 4 de dezembro, contenção a 5, avaliação dos investigadores a 11, terceiro relatório a 16, e a loja de volta às 10:00 do dia 17. Treze dias sem vendas online no maior mês de compras do ano, com outros serviços suspensos: reservas em loja, encomendas de impressão personalizada, ecrãs nas lojas e partes das aplicações das quatro marcas.

Isso expõe o custo de um desenho comum: uma só identidade de cliente ao serviço de quatro marcas. É eficiente de construir e concentra o risco. Uma única falha na camada partilhada parou os acessos na The North Face, Helly Hansen, Neutralworks e Canterbury ao mesmo tempo.

A resposta foi rápida no início e lenta no fim. Detetar às dez da noite e conter antes do amanhecer são algumas horas, o que é bom. Confirmar a extração levou seis dias, e voltar a vender treze. É normal em informática forense, que tem de reconstruir o que aconteceu antes da contenção, mas também significa que cada dia extra é pago pelo comerciante e não pelo atacante.

### O que a empresa fez bem e o que falta

A Goldwin publicou três relatórios em dez dias, com datas e causas, disse o que não foi levado além do que foi, e declarou que não pedirá dados de conta, dados de cartão nem um PIN por telefone ou e-mail. É um padrão de divulgação melhor do que o de muitas empresas.

Ficam três perguntas. Primeira, quantas pessoas e não quantos registos. Segunda, se as palavras-passe com hash têm sal suficiente para resistir à quebra. Terceira, se os outros sistemas de integração foram revistos ou se só foi fechada a porta que o atacante usou.

Junte-se a pergunta da notificação. Na prática, as grandes empresas japonesas preferem a divulgação voluntária precoce, porque o atraso se transforma numa história maior. A Goldwin fê-lo, mas ainda não disse como as cartas chegarão a quem comprou uma vez há anos e já não é cliente ativo, nem às pessoas por trás de moradas de entrega cujos e-mails talvez nem tenha.

### A lição para o comércio

O incidente não diz que a montra foi descuidada. Diz que a camada intermédia entre sistemas precisa da revisão: privilégio mínimo para as contas de integração, rotação de segredos, registo de cada consulta grande à base de dados e monitorização dos dados que saem da rede, não só do tráfego que entra.

Para os clientes, o passo imediato é simples: mudar a palavra-passe se a conta ainda existe, não a reutilizar noutro sítio e tratar qualquer mensagem em japonês que leve o nome e a morada exatos como suspeita até prova em contrário.

Mais neste site: as reservas da Frontier no servidor do atacante, a fuga da Pizza Hut Japão e a fuga da CDS Superstores.
