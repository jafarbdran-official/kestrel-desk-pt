---
title: "Roubo de sessão do WhatsApp: terminar sessão já não chega, e o documento que abres é o que concede permissões de administrador"
date: "2026-12-25"
category: "Segurança corporativa"
slug: "roubo-de-sessao-do-whatsapp-terminar"
summary: "A unidade de investigação da Acronis publicou os detalhes de uma vasta operação de roubo de contas de WhatsApp dirigida a pequenas e médias empresas da Ásia-Pacífico, em particular do Sudeste Asiático, segundo o The Hacker News a 23 de dezembro."
cover: "/assets/covers/roubo-de-sessao-do-whatsapp-terminar.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

A unidade de investigação da Acronis publicou os detalhes de uma vasta operação de roubo de contas de WhatsApp dirigida a pequenas e médias empresas da Ásia-Pacífico, em particular do Sudeste Asiático, segundo o The Hacker News a 23 de dezembro. O investigador da unidade Oleg Ishanov disse que um único ator ou um pequeno grupo toma contas empresariais de WhatsApp através de um único agente corrompido, envia faturas falsas a clientes e depois rouba informação de email, nuvem e contas bancárias.

O método começa com um documento de trabalho falso que chega pelo WhatsApp e que, ao ser aberto através do WhatsApp Web ou da aplicação de ambiente de trabalho, instala um programa legítimo de acesso remoto, o agente ManageEngine Endpoint Central. Esse agente liga-se a um servidor remoto controlado pelo atacante, e daí a sessão de WhatsApp Web da vítima é copiada com ferramentas nunca antes documentadas chamadas WA Extractor e WA Sync, o que coloca a conta da vítima nas mãos do atacante sem palavra-passe, sem código de uso único e sem leitura de código QR. A infraestrutura de servidores mais antiga deste tipo data de maio de 2026, foram acrescentados servidores novos entre junho e outubro, e foram contados cerca de cinquenta endereços de servidor maliciosos.

A condição técnica que torna isto possível merece explicação porque não é uma falha do WhatsApp: a confiança no WhatsApp Web não é uma palavra-passe pedida de cada vez mas uma sessão guardada no navegador. Quem lê os ficheiros do navegador numa máquina lê a sessão, e pode carregá-la no seu próprio navegador para que o sistema o veja como titular da conta. É por isso que os investigadores dizem que uma sessão roubada pode estar em uso minutos depois de ser capturada, e por isso o WA Sync não para na sessão do WhatsApp mas recolhe todos os cookies do navegador e as palavras-passe guardadas, expondo email, banca e nuvem pela mesma via.

A entrada não é um exploit complexo mas um sim humano: o documento falso pede à vítima permissões de administrador através da janela de controlo de contas de utilizador do Windows, repetindo o pedido até cem vezes, e algumas variantes usam uma técnica conhecida para contornar essa janela. Quem clica sim entrega a um programa legítimo permissões suficientes para tudo o que se segue, e isso é o mais inquietante do caso: as ferramentas não são todas maliciosas em si mesmas, um agente de gestão de equipamentos conhecido, ferramentas de sistema e um documento de trabalho.

Quem está realmente exposto aqui? O funcionário que usa o WhatsApp Web ou a aplicação de ambiente de trabalho num computador Windows e abre documentos de trabalho que chegam de clientes ou fornecedores, numa empresa pequena sem equipa técnica que distinga um agente de gestão legítimo de um falso. Quem pensa estar exposto e não está são os que usam o WhatsApp só no telefone e nunca abrem a versão web: esta via precisa de um computador e de um programa que se instala, não de uma mensagem num telefone.

A consequência fácil de ignorar é que a conta roubada serve para escalar o ataque: as faturas falsas vão para partes que confiam na conta, a mensagem chega de um remetente que a nova vítima conhece, e a infeção viaja pela própria confiança sobre a qual o negócio foi construído.

A decisão que um responsável de uma pequena ou média empresa deve tomar resume-se a quatro pontos. Primeiro, nenhuma permissão de administrador para um documento: aparecer a janela de controlo de contas ao abrir um ficheiro de trabalho é razão suficiente para parar, e um funcionário não deve clicar sim num pedido que não entende. Segundo, tratar a sessão do WhatsApp Web como credencial: terminar periodicamente as sessões não usadas, rever os dispositivos ligados nas definições da aplicação e manter o WhatsApp Web num perfil de navegador separado sem palavras-passe guardadas. Terceiro, vigiar instalações não autorizadas de ferramentas de acesso remoto, porque o atacante aqui usa uma ferramenta legítima e não precisa de software malicioso para começar. Quarto, um plano de resposta escrito que saiba que terminar sessão no WhatsApp não basta, porque o agente permanece na máquina e volta por uma sessão nova, e o primeiro passo é isolar o dispositivo e remover o agente antes de reemitir todas as sessões e palavras-passe.

Há uma lição sobre a confiança no próprio canal de trabalho: as empresas da região usam o WhatsApp como canal principal de negócio, por isso este padrão de ataque não precisa de tradução, porque uma fatura falsa no WhatsApp não espanta ninguém. O que muda é que quem abre o documento deve saber que a sua origem não é necessariamente quem aparece na conversa.

O que não sabemos: quantas empresas foram atingidas nesta operação, quanto foi roubado, se as contas foram usadas em transferências reais e se a própria empresa emitiu um aviso formal aos utilizadores. O que sabemos é que a infraestrutura continua de pé, que os investigadores contaram cerca de cinquenta servidores e que este tipo de operação se mede por quantos clicaram sim, não por quantos romperam uma firewall.

### Artigos relacionados

O preço ficou normal: como a regra de que se é barato demais é fraude deixou de valer

Duas fugas de dados na Ásia: a SOOP relata 668 membros expostos por injeção de SQL e a Atlas Kitchen avisa clientes em Singapura

Emirados: o prazo dos SMS termina a 31 de dezembro, e o falsificador do remetente trabalhava a partir de um intermediário, não da rede
