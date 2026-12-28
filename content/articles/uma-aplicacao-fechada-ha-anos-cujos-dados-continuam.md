---
title: "Uma aplicação fechada há anos cujos dados continuam num antigo fornecedor: a lição da Koufu de que fechar um serviço não é apagá-lo"
date: "2026-12-15"
category: "Vazamentos de dados"
slug: "uma-aplicacao-fechada-ha-anos-cujos-dados-continuam"
summary: "Em 15 de dezembro, a operadora de foodcourts singapurense Koufu confirmou que uma fuga em 26 de maio afetou a sua descontinuada EAT App, e que um terceiro não autorizado acedeu a uma cópia de segurança arquivada alojada por um antigo fornecedor externo de TI, segundo o The Straits Times."
cover: "/assets/covers/uma-aplicacao-fechada-ha-anos-cujos-dados-continuam.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

Em 15 de dezembro, a operadora de foodcourts singapurense Koufu confirmou que uma fuga em 26 de maio afetou a sua descontinuada EAT App, e que um terceiro não autorizado acedeu a uma cópia de segurança arquivada alojada por um antigo fornecedor externo de TI, segundo o The Straits Times. O jornal noticiou que os registos expostos incluíam nomes, endereços de e-mail, números de telemóvel e palavras-passe cifradas, que não havia dados de cartões, e que o servidor não continha dados posteriores a abril de 2022. A empresa disse que o incidente estava "totalmente contido", que a base de dados foi apagada até 30 de setembro e que tinha notificado a Comissão de Proteção de Dados Pessoais.

O incidente é pequeno em número e grande em lição. A aplicação já não existe, e um utilizador não pode abrir conta para mudar uma palavra-passe, verificar algo ou ver se o seu nome está no ficheiro. Quando um serviço fecha, a interface que ligava o utilizador à empresa desaparece, mas os dados ficam noutro lugar: com o fornecedor, numa cópia de segurança ou num arquivo pelo qual já ninguém é responsável.

A condição técnica aqui é que o fim da relação com um fornecedor não significa o fim dos dados no fornecedor. O antigo fornecedor alojava a cópia e continuou a guardá-la depois de o contrato terminar e de a aplicação fechar. Normalmente ninguém segue esse ficheiro, porque a equipa do projeto foi dissolvida, o responsável mudou e a aplicação saiu da lista de prioridades. É assim que uma cópia arquivada se torna mais importante do que o próprio sistema: ninguém a vigia, ninguém a atualiza e ninguém sabe que continua acessível.

Os expostos aqui são um grupo concreto: quem usou uma aplicação que já não existe. Normalmente não recebem aviso, porque a empresa pode não ter a morada atual, e a morada registada em 2021 pode estar abandonada. As palavras-passe cifradas dessa altura podem ser fracas hoje e podem estar reutilizadas noutros sítios, e é esse o risco real: não dados de cartão, mas uma chave velha para uma porta nova.

A decisão para uma empresa que fecha qualquer serviço resume-se a quatro pontos. O primeiro é um registo de serviços descontinuados e dos seus dados, não apenas dos ativos. O segundo é que o contrato preveja o apagamento no fim da relação e não "a pedido", com prova escrita. O terceiro é dizer aos utilizadores no fecho que os seus dados serão apagados e quando, porque é o único momento em que têm oportunidade de mudar as palavras-passe. O quarto é uma revisão um ano depois do fecho, porque as cópias de segurança sobrevivem aos projetos.

O momento da divulgação merece uma pausa, porque faz parte da história. O incidente ocorreu em maio e a confirmação pública chegou em dezembro. O jornal diz que a empresa o confirmou agora e que a base foi apagada em setembro. Não sei, pelo que foi publicado, quando a empresa o soube pela primeira vez, e essa é uma diferença material: descobrir tarde é uma coisa, notificar tarde é outra. O leitor deve separar as duas e fazer a pergunta certa: quando se soube e quando foi o regulador informado.

Uma nota sobre o fornecedor também é justificada, porque se repete de cada vez. Um fornecedor comprometido anos depois de terminar um contrato não foi comprometido "agora": há uma porta aberta desde então. Uma empresa que fecha um serviço e acredita que a relação terminou com uma assinatura descobre que os dados estão no fornecedor e não no seu próprio armazém, e que a responsabilidade continua a ser sua perante o regulador e as pessoas cujos dados foram levados.

O que um utilizador deve fazer é limitado mas útil. Primeiro, mudar a palavra-passe em qualquer outro sítio onde tenha sido reutilizada, porque a cifragem não protege para sempre uma palavra-passe fraca. Segundo, aceitar que o aviso pode nunca chegar e procurar notícias sobre serviços usados no passado. Terceiro, tratar como suspeita qualquer mensagem que mencione a aplicação descontinuada, porque quem leu o ficheiro conhece o nome da aplicação e sabe que o utilizador pode tê-lo esquecido.

O que não se sabe deve ser dito: a empresa não revelou o número de utilizadores afetados, como se chegou à cópia, quanto tempo esteve exposta, nem se as palavras-passe foram decifradas. O que está estabelecido é que uma aplicação descontinuada deixou os seus dados num antigo fornecedor, que o incidente se tornou público sete meses depois, que a empresa diz tê-lo contido e apagado a base de dados, e que a lição mais ampla é que o apagamento tem de ser exigido, documentado e verificado, porque os serviços terminam e as cópias de segurança não terminam sozinhas. Um utilizador não tem hoje forma de verificar nada por si.

Tradução automática; não revisada por um editor. A versão em árabe é a de referência.
