---
title: "Singapura: 1,1 milhões de registos saíram por uma aplicação de inquéritos, e a descoberta veio quatro meses depois"
date: "2026-12-24"
category: "Vazamentos de dados"
slug: "singapura-11-milhoes-de-registos-sairam"
summary: "A NHG Health e a Synapxe, agência que gere os sistemas informáticos da saúde pública de Singapura, informaram num comunicado conjunto na quinta-feira, 24 de dezembro de 2026, que os dados pessoais de cerca de 1,1 milhões de pessoas foram acedidos sem autorização através do sistema de gestão de relações com clientes do grupo."
cover: "/assets/covers/singapura-11-milhoes-de-registos-sairam.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

O que foi alcançado foram nomes, contactos, números de identidade nacional, idades e códigos administrativos que indicam doenças crónicas. Os registos médicos, os dados de cartões e a informação bancária estão em sistemas separados e não foram afetados, segundo o comunicado.

A descoberta não veio de dentro do sistema de saúde mas da observação de padrões. A 22 de dezembro foi sinalizado um acesso invulgar durante uma verificação rotineira de ameaças, e a análise dos registos históricos mostrou atividade suspeita desde agosto e setembro, com indícios preliminares de acesso não autorizado em três ocasiões nesses dois meses.

O ponto de entrada não foi um portal de registos clínicos mas uma aplicação de inquéritos de satisfação exposta à internet e ligada ao sistema. O ministro da Saúde, Ong Ye Kung, disse que a intrusão entrou no sistema por essa aplicação, que entrou em serviço em junho e não registou intrusões desde uma atualização de segurança em outubro.

A fragilidade estava num serviço de um fornecedor usado para os inquéritos de experiência do cliente. O ministro nomeou entre os envolvidos a NTT, a Avanade, a Microsoft, a Sitecore e a Vercel. Essa dispersão é parte do problema: quanto mais partes tocam numa só aplicação, mais lento é estabelecer de quem era a falha explorada.

Num detalhe técnico que explica a distância entre a atividade e a descoberta, o comunicado indicou que o acesso usou uma chave de sessão mal utilizada, o que torna mais difícil separar acesso autorizado de não autorizado. Para a monitorização a sessão parecia legítima, porque a sessão o era; a diferença estava em quem estava por trás.

O sistema afetado está alojado numa nuvem externa e separado fisicamente dos sistemas clínicos críticos e dos registos médicos, o que explica que estes tenham ficado fora. A separação física não protege o que a camada administrativa recolhe: um nome, um número de identidade, uma idade e um código de doença crónica, juntos, bastam para construir uma mensagem de phishing convincente.

O ministro disse que não há até agora provas de que os dados tenham sido alterados, corrompidos, descarregados ou extraídos, que não houve exigência de resgate e que o incidente parece outro ataque oportunista com ferramentas de inteligência artificial. As verificações iniciais não mostraram falhas semelhantes na SingHealth nem na NUHS.

O caso foi comunicado à agência de cibersegurança e à comissão de proteção de dados, foi apresentada queixa policial, a conta afetada foi desativada e a aplicação de inquéritos retirada. Um dia antes, Singapura elevou o nível nacional de alerta de ameaça cibernética para um estado de alerta reforçado após o aumento de incidentes nos últimos meses.

O caso não mostra a fraqueza de um hospital, mas que a camada que recolhe dados de pacientes para fins administrativos e inquéritos é a menos protegida e a mais cumulativa. O registo está atrás de um muro, a aplicação de inquéritos olha para a internet, e os mesmos dados encontram-se no meio. Quem responde pelos quatro meses entre agosto e 22 de dezembro ainda não foi dito.
