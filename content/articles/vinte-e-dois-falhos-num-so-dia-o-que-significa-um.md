---
title: "Vinte e dois falhos num só dia: o que significa um catálogo de vulnerabilidades exploradas a encher-se de falhas com quatro anos"
date: "2026-12-16"
category: "Vulnerabilidades"
slug: "vinte-e-dois-falhos-num-so-dia-o-que-significa-um"
summary: "Em 16 de dezembro, a agência norte-americana de cibersegurança e infraestruturas anunciou que acrescentou 22 vulnerabilidades ao seu catálogo de vulnerabilidades com exploração conhecida, «com base em provas de exploração ativa», segundo o aviso publicado no seu site."
cover: "/assets/covers/vinte-e-dois-falhos-num-so-dia-o-que-significa-um.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

Em 16 de dezembro, a agência norte-americana de cibersegurança e infraestruturas anunciou que acrescentou 22 vulnerabilidades ao seu catálogo de vulnerabilidades com exploração conhecida, «com base em provas de exploração ativa», segundo o aviso publicado no seu site. A lista merece leitura: uma falha em firewalls Zyxel de 2022, duas em produtos Apple do mesmo ano, uma em Apache Tomcat de 2023, uma em Chromium de 2024, uma em Apache HTTP Server do mesmo ano, uma em Grafana, uma em Argo CD, uma em Liferay, ao lado de falhas mais recentes, incluindo uma em ONLYOFFICE explorada como dia zero.

Este anúncio difere dos avisos da semana passada não só no número mas na composição. As listas anteriores traziam falhas publicadas há dias, e a pergunta era se valia a pena corrigir naquela noite. Esta traz falhas com anos, algumas em produtos que qualquer engenheiro de redes conhece, e ainda assim o catálogo diz que estão a ser exploradas em 2026. Isso significa que há sistemas ainda com versões antigas, que quem os explora sabe disso, e que a correção nunca foi tecnicamente complicada.

A condição técnica que torna uma falha antiga explorável hoje é simples e incómoda: o software que não é atualizado fica como está, e uma vulnerabilidade não expira com o tempo. Fica aberta até alguém a fechar. Firewalls e equipamentos de bordo são os mais expostos a este esquecimento, porque ninguém lhes toca enquanto funcionam, porque atualizá-los exige uma janela de manutenção e porque ninguém tem uma lista completa deles. Quando uma falha de 2022 entra no catálogo em 2026, a mensagem não é que há um ataque novo, mas que há ativos esquecidos.

O grupo que se julga a salvo é o primeiro em perigo: a organização que diz não usar produtos antigos. A lista não descreve produtos estranhos mas Apache, Tomcat, firewalls e ferramentas de implementação, componentes presentes em quase qualquer ambiente, normalmente nas suas bordas e não no seu centro: uma passagem antiga para um serviço interno, uma instância de teste nunca apagada, um equipamento de filial que ninguém visita. Essas bordas são o que nunca aparece num inventário construído de memória.

Uma nota sobre a mistura de produtos. A lista contém uma firewall, um servidor web, uma ferramenta de implementação, uma plataforma de análise, uma suite de escritório e uma plataforma de gestão de conteúdos. Essa mistura não é casual: são todos componentes na fronteira entre a rede e o mundo, ou usados para administrar ambientes inteiros. Explorá-los dá a um atacante não um ponto de apoio numa máquina mas um lugar num ponto por onde todos passam, e é isso que explica porque ficam no catálogo anos depois de divulgados.

Pode acrescentar-se uma questão de governação. O catálogo é uma ferramenta para vincular agências federais norte-americanas, mas na prática tornou-se uma referência global, porque empresas e instituições noutros países o usam como sinal do que é explorado. Isso cria uma situação estranha: um documento interno de uma autoridade torna-se norma para organismos que não lhe respondem, e é lido como se fosse vinculativo. Uma organização noutro país pode então ser julgada por uma norma que nunca aceitou, e esse debate ainda não começou.

A decisão para uma organização não é só sobre corrigir, porque a própria agência acrescentou uma condição mais importante: as agências devem verificar se um atacante comprometeu o sistema antes de aplicar a correção, segundo a descrição no aviso da diretiva operacional vinculativa para agências federais. Essa condição é a diferença entre uma organização que fecha a porta e uma que fecha a porta e revistа a casa. Uma falha explorada durante semanas não desaparece com uma atualização, e quem entrou pode ter deixado algo que a sobrevive.

O lado da capacidade merece uma pausa, porque 22 falhas num dia não é só um evento de segurança mas um evento operacional. Cada falha exige identificar os seus ativos, testar a atualização, agendar uma janela e escrever documentação. Fazê-lo 22 vezes num dia só é possível para uma organização com um inventário exato e implementação automatizada. Uma que trabalha com folhas de cálculo manuais simplesmente não termina, e as suas prioridades serão definidas pela voz mais alta e não pela exposição real.

O que o aviso não diz deve ser dito: não é nomeado nenhum ator para nenhuma destas explorações, não há números de vítimas e não há explicação de porque este número chegou num só dia. O que está estabelecido é que foram acrescentadas 22 falhas, que algumas têm anos, que a agência pede às suas agências que procurem sinais de compromisso antes de corrigir, e que a pergunta que decide se isto é uma história passageira não é a contagem mas quantos sistemas continuarão sem correção dentro de uma semana. Por isso a pergunta prática depois deste dia não é que falhas corrigir, mas quem tem a lista completa dos seus ativos.

Mais neste site: a chave de assinatura roubada no vCenter, a fuga da plataforma Yotpo e a fuga na Yodobashi.
