---
title: "Japão: um portal de consulta de poupança-reforma continha números de conta e 850 PIN, e o número pequeno é o risco grande"
date: "2026-12-25"
category: "Vazamentos de dados"
slug: "japan-sumitomo-mitsui-trust-portal-850-pins"
summary: "O Sumitomo Mitsui Trust Bank anunciou a 21 de dezembro que o seu portal online Sumitomo Mitsui Trust Life Guide e sistemas relacionados sofreram acesso não autorizado e que informação de clientes pode ter vazado. Os dados chegam a cerca de 3,77 milhões de registos."
cover: "/assets/covers/japan-sumitomo-mitsui-trust-portal-850-pins.webp"
tags: ["Japão", "banca", "poupança-reforma", "PIN", "setor financeiro"]
---

O Sumitomo Mitsui Trust Bank anunciou a 21 de dezembro que o seu portal online Sumitomo Mitsui Trust Life Guide e sistemas relacionados sofreram acesso não autorizado e que informação de clientes pode ter vazado — segundo o ASCII.jp a 22 de dezembro e o Japanities no mesmo dia, citando o anúncio japonês. Os dados envolvidos chegam a cerca de 3,77 milhões de registos: uns 3,6 milhões relativos a pensões de contribuição definida e cerca de 170.000 pedidos de planos de poupança.

O banco disse que detetou o acesso não autorizado a 18 de dezembro e desligou o site afetado das redes externas, que a 19 de dezembro encontrou vestígios de que um terceiro tinha visto dados de clientes, e que investiga se os dados foram extraídos. Os registos de pensões incluem nomes, datas de nascimento e números básicos de pensão, e para cerca de 210.000 pessoas que recebem pagamentos também os montantes e os números das contas onde são creditados. Os registos de poupança incluem nomes, datas de nascimento e montantes poupados, e em 850 casos o PIN do cartão pode ter vazado. O banco disse ter tomado medidas de proteção para as contas afetadas, contactar diretamente os titulares, e que até ao anúncio não foi confirmado uso indevido nem dano financeiro.

A notícia pode ler-se como um incidente enorme ou como um incidente preciso, e a diferença entre as duas leituras merece uma pausa. Quem lê 3,77 milhões assume um risco distribuído por igual, mas o risco real concentra-se em três campos pequenos: os números de conta dos beneficiários, os números básicos de pensão e o PIN de 850 cartões. O incidente grande não está nos números grandes mas nos campos que abrem dinheiro ou provam identidade.

A condição técnica não é complexa: um portal onde um titular vê um saldo e apresenta um pedido de poupança, pelo que dados de identidade e dados financeiros se juntam num lugar acessível de fora. O erro estrutural é que um campo como o PIN de um cartão não deveria estar na base de dados de um portal de consulta, porque o portal deve mostrar um saldo, não entregar dinheiro. Esse campo estar onde não é necessário faz de qualquer falha nesse lugar uma falha sobre o dinheiro.

Quem está realmente exposto? O beneficiário de pagamentos, porque o número da conta e o montante são conhecidos de quem leu o registo, uma combinação usada numa mensagem de phishing convincente: aqui é o banco, há uma atualização dos seus dados de transferência. Depois os 850 titulares de cartões, porque o PIN junto ao número do cartão significa um levantamento antes de alguém ler um aviso. Para os restantes milhões o risco é publicidade e phishing e não levantamento direto, o que não os torna seguros, torna o seu risco diferente.

Quem pensa estar exposto sem estar? Todo o cliente do banco que não usa este portal concreto. O portal diz respeito a membros de pensões de contribuição definida e a candidatos a planos de poupança, e o banco tem outros serviços não mencionados no anúncio. Confundir «um banco cujo portal foi comprometido» com «todas as contas do banco estão expostas» prejudica mais a confiança do que o dinheiro e afasta da ação certa.

A frase que merece mais atenção no anúncio é «não foi confirmado dano financeiro». É uma frase sobre o tempo, não sobre a segurança: significa que não tinha aparecido vestígio a 21 de dezembro, não que não aparecerá. Em incidentes com PIN e números de conta o vestígio costuma aparecer semanas depois, quando os dados são usados num levantamento ou transferência, e por isso a resposta certa não termina com o anúncio.

A decisão que um responsável de uma instituição financeira árabe perante um caso semelhante deveria tomar resume-se a quatro pontos. Primeiro separar os dados de movimento dos dados de consulta: o PIN e os números de conta completos não ficam num sistema de onde se mostra um saldo. Segundo determinar o que o portal não precisa e mascará-lo ou removê-lo, porque cada campo extra é uma obrigação permanente. Terceiro vigiar padrões e não apenas incidentes: um terceiro a consultar grandes volumes em pouco tempo é um sinal visível antes da reclamação. Quarto um plano de notificação que distinga quem deve mudar um PIN hoje de quem deve vigiar uma conta, porque um aviso geral único produz ou pânico ou indiferença.

Fica um ponto sobre o setor financeiro da região: muitos portais que permitem ver um saldo ou apresentar um pedido guardam mais dados do que mostram, porque foram construídos sobre uma só base em vez de dois sistemas. A diferença não é um custo extra grande mas uma decisão de desenho tomada antes do incidente, não depois.

O que não sabemos: se os dados foram realmente extraídos, a quantas pessoas dizem respeito os PIN após verificação, se foram usados e quem entrou. O banco diz que investiga, e essa é a resposta honesta nesta fase.
