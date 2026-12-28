---
title: "Coreia do Sul: 80 mil utilizadores em dois sites públicos de emprego, e a falha foi um contorno de autenticação"
date: "2026-12-28"
category: "Vazamentos de dados"
slug: "korea-hrd-authentication-bypass"
summary: "O Serviço de Desenvolvimento de Recursos Humanos da Coreia, agência sob o ministério do Trabalho, anunciou a 20 de dezembro que os dados de 80.839 utilizadores dos seus sites Normas Nacionais de Competências e Banco de Competências Profissionais tinham vazado após um ataque externo aos dois sites."
cover: "/assets/covers/korea-hrd-authentication-bypass.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

O detalhe técnico do comunicado é o mais importante: a 18 de dezembro, por volta das 9h42, a agência detetou sinais de uma tentativa externa de aceder a dados pessoais de utilizadores «sem passar pelos procedimentos normais de autenticação». O problema não foi uma palavra-passe roubada, mas um caminho no sistema que permite ler dados sem perguntar a quem lê quem é. A agência bloqueou a rota anómala de imediato, comunicou o incidente às autoridades competentes, criou um centro de resposta de emergência e avisou os afetados por SMS e email a 20 de dezembro.

Isso significa que é o tipo de falha que não deixa rasto nos registos de acesso dos utilizadores, porque o utilizador nunca fez parte da operação. Por isso a deteção depende de vigiar padrões, não de uma queixa de utilizador nem de um alerta sobre uma palavra-passe exposta.

Quem está realmente exposto? Não quem perdeu a palavra-passe, mas quem apareceu numa lista. Os nove campos não contêm um número secreto, mas bastam para construir uma imagem completa de uma pessoa: nome, idade, sexo, morada, telefone e cargo. Esse último campo é o mais perigoso neste contexto, porque estes dois sites existem para quem procura emprego e para quem tem certificados profissionais. A fuga não diz «esta é uma pessoa», diz «esta pessoa procura emprego e trabalha agora num determinado lugar».

Vale a pena saber porque estes sites contam: as Normas Nacionais de Competências são um quadro que as instituições públicas usam no recrutamento, e o Banco de Competências reúne certificados, cursos e o percurso de formação de uma pessoa. O processo não é só uma identificação pessoal, é um percurso profissional completo, utilizável para usurpar uma qualificação ou afirmar que alguém tem um certificado que nunca obteve.

Este tipo de dados é mais perigoso num contexto de emprego do que uma palavra-passe, porque toca no que o seu titular já não pode esconder: quem procurava emprego em silêncio, sem o empregador saber, ficou exposto, e quem ocupa um cargo público concreto tem agora o nome e o título ao alcance de quem queira fazer-se passar por ele ou construir uma mensagem de phishing convincente.

A decisão de que um responsável técnico de um organismo público precisa começa num ponto: a autenticação não é o ecrã de entrada. Primeiro: inventariar cada caminho que devolve dados pessoais e perguntar de cada um se verifica quem pergunta ou confia em que o link é desconhecido. Segundo: vigiar os pedidos que chegam sem sessão autenticada, porque o seu aumento ou a repetição num padrão é um sinal que não se lê nos registos de entrada. Terceiro: reduzir os campos que cada caminho devolve ao que o ecrã precisa, porque um campo não devolvido não se rouba. Quarto: o momento do aviso, e a agência fez bem ao avisar em dois dias, porque a rapidez é a diferença entre um utilizador preparado para uma mensagem suspeita e um que a abre.

Uma distinção importa: os dados vazados não são credenciais e não bastam por si para tomar uma conta. Mas bastam para construir uma mensagem que pareça vir da agência e peça «completar o perfil profissional» ou «atualizar o certificado». A agência disse que avisou todos por SMS e email, o que significa que qualquer mensagem posterior a pedir mais não é dela.

Um utilizador afetado pode fazer hoje uma coisa útil: esperar uma mensagem que nomeie o seu cargo com precisão. Uma mensagem que conhece a sua função atual e pede para «atualizar o certificado» ou «completar o processo» é aquela em que se deve parar, não a que se abre depressa porque parece familiar. Uma agência que avisou por SMS e email não precisa de outro canal depois.

O contexto que faz disto um padrão: dois sites públicos de um país, numa semana, atacados de duas formas diferentes, um por rascunhos de pedidos nunca submetidos, outro por um caminho de leitura sem autenticação. Ambos partilham uma causa: uma camada de interface que devolve mais dados do que precisa, com mais confiança do que merece.

E devemos dizer o que o comunicado não diz: nada sobre quem atacou, nada sobre quanto tempo ficou, nada sobre tentativas anteriores falhadas e nada sobre quanto tempo o caminho esteve aberto antes de 18 de dezembro. A agência diz que continua a investigar eventuais danos adicionais.

A lição prática para quem constrói hoje um serviço público: cada caminho que devolve dados pessoais deve responder a duas perguntas antes do lançamento, quem és tu, e porque precisas deste campo. Um caminho que responde à primeira com «ninguém» é uma vulnerabilidade que ainda não foi encontrada.
