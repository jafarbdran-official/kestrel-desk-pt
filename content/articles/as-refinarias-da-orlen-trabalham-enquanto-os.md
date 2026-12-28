---
title: "As refinarias da Orlen trabalham enquanto os pagamentos tropeçam: como os sistemas de um gigante da energia foram feitos para funcionar em ilha"
date: "2026-12-17"
category: "Segurança corporativa"
slug: "as-refinarias-da-orlen-trabalham-enquanto-os"
summary: "Atualização de 20 de dezembro de 2026: o ministro polaco da Digitalização, Krzysztof Gawkowski, confirmou a 18 de dezembro que o ataque à Orlen foi um ataque com ransomware e que os serviços de segurança do Estado ajudam a empresa, segundo o jornal The Record e o site Heise."
cover: "/assets/covers/as-refinarias-da-orlen-trabalham-enquanto-os.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

Atualização de 20 de dezembro de 2026: o ministro polaco da Digitalização, Krzysztof Gawkowski, confirmou a 18 de dezembro que o ataque à Orlen foi um ataque com ransomware e que os serviços de segurança do Estado ajudam a empresa, segundo o jornal The Record e o site Heise. O alcance do impacto alargou-se face ao descrito acima: falharam os pagamentos com cartão nas estações de serviço, a empresa suspendeu temporariamente as operações das suas filiais na Lituânia e na Eslováquia, a capacidade da Orlen Unipetrol na Chéquia para tratar encomendas de combustível por grosso e organizar entregas foi afetada, e o abastecimento de combustível no aeroporto de Varsóvia-Chopin atrasou-se. A empresa disse que a distribuição a partir dos armazéns regressava gradualmente, que as suas refinarias e instalações energéticas funcionaram sem interrupção e que a refinaria de Płock foi isolada dos sistemas centrais por precaução. No mesmo dia a polaca Toruń anunciou que investiga uma possível intrusão nos sistemas de duas das suas filiais e o possível roubo de dados de clientes, e o porta-voz do Governo, Adam Szłapka, disse que as autoridades não têm informação que ligue os dois incidentes. Nenhuma entidade oficial atribuiu o ataque a um Estado, e a Orlen disse que ele «talvez tenha vindo do Leste».

A 17 de dezembro, a polaca Orlen disse num comunicado do seu gabinete de imprensa, difundido pela agência polaca PAP, que sofreu um ciberataque «provavelmente vindo do leste», que o estava a contrariar e que as suas refinarias operavam sem interrupção. O gabinete acrescentou que os clientes podiam ter dificuldades temporárias com pagamentos por cartão, e que o sistema «está desenhado para poder operar em modo ilha». A agência Anadolu noticiou que o ataque perturbou as operações da empresa em três países, enquanto a Cybernews noticiou que a companhia parou o comércio de gás.

A frase mais importante do comunicado não é sobre o ataque mas sobre o desenho: pode funcionar em modo ilha. Isso significa que o sistema foi construído para se desligar da rede externa e continuar a funcionar por dentro. É a diferença entre uma empresa de energia que fecha uma refinaria porque a sua rede foi comprometida e outra que fecha uma ligação porque a sua refinaria não precisa dela. O desenho não é um detalhe de engenharia casual mas uma decisão estratégica tomada há anos e cobrada hoje.

A condição técnica que o permite é a separação das redes operacionais das redes de negócio. Uma refinaria corre em sistemas de controlo que não precisam de internet, atrás de passagens que os separam dos sistemas de escritório. Quando se deteta atividade suspeita, corta-se a ponte, não as duas margens: a refinaria continua e os serviços que passam pela rede cortada param, incluindo pagamentos, faturação de gás e comércio de gás. É por isso que o quadro parece contraditório: uma refinaria a trabalhar, um site talvez não, e um cliente que não consegue pagar.

O grupo que se julga longe é o primeiro em perigo: a empresa que liga tudo a tudo porque é mais fácil de gerir. A separação parece custo extra nos dias normais: dois sistemas, dois conjuntos de permissões, duas cópias de dados. O seu valor só aparece no dia em que o lado do escritório é comprometido, e aí é a diferença entre perder dados e perder produção. As empresas sem essa separação muitas vezes não sabem que lhes falta, porque ninguém tentou puxar a ligação.

Um detalhe dos pagamentos merece atenção, porque se repete em cada incidente de energia. Os sistemas de pagamento não fazem parte da rede de controlo, mas estão ligados aos sistemas de negócio, e quando estes são cortados, a cobrança para. Uma empresa que planeou produção contínua não planeou necessariamente venda contínua, e essa é a diferença entre operar e receber. A lição é que um plano de continuidade tem de cobrir o dinheiro, não só as máquinas.

Pode acrescentar-se uma pergunta sobre coordenação regional. Uma empresa que opera em três países precisa de saber que subsidiária foi atingida primeiro, porque cortar ligações num país pode deixar outro exposto. Essa coordenação não se constrói durante um incidente; exige um acordo prévio sobre quem lidera a resposta, quem pode ordenar um corte de rede em cada subsidiária e em que ordem.

A atribuição merece uma pausa. O gabinete disse que o ataque era «provavelmente do leste», uma formulação que as empresas usam quando não querem atribuir a um Estado. Difere de uma atribuição oficial de governo e de um relatório técnico que nomeia um ator. O leitor deve separar as três, porque cada uma tem uma consequência diferente: a empresa protege-se, o governo responde e o relatório técnico ajuda os outros.

O segundo grupo esquecido é o pequeno consumidor. Uma empresa deste tamanho vende combustível a casas e empresas e gere cartões de fidelização e postos. Quando os pagamentos tropeçam, não é só o mercado financeiro que é afetado mas a pessoa de pé numa bomba com um cartão que não funciona. Esse dano não aparece num comunicado sobre «operações contínuas», porque não é sobre operações mas sobre pessoas.

O que não se sabe deve ser dito: a empresa não revelou como entrou o atacante, quanto tempo ficou, se saíram dados ou quem é responsável. O que está estabelecido é que as refinarias da Orlen trabalham, que os pagamentos foram perturbados, que o comércio de gás parou e que a empresa atribui ao seu desenho ter evitado o pior. A lição mais ampla é que a segurança energética não se mede pelo número de firewalls mas pelo número de ligações que se podem cortar sem parar a produção, e esse número tem de ser conhecido antes do incidente. O valor desse desenho só se vê num dia como este, e o que se pagou pela separação recupera-se numa só hora.

Mais neste site: quatro dos cinco maiores bancos da Coreia, os dados de crianças em cartões pré-pagos e a fuga da Goldwin.

Também em árabe: النسخة العربية · e em inglês: English version.
