---
title: "Japão: um portal para consultar poupanças de reforma guardava números de conta e 850 PIN, e o número pequeno é o risco grande"
date: "2026-12-25"
category: "Vazamentos de dados"
slug: "japao-um-portal-para-consultar"
summary: "O banco Sumitomo Mitsui Trust anunciou a 21 de dezembro que o seu portal Sumitomo Mitsui Trust Life Guide e sistemas associados sofreram acesso não autorizado e que informação de clientes pode ter sido exposta, segundo o ASCII.jp a 22 de dezembro e o Japanities no mesmo dia, citando o anúncio japonês."
cover: "/assets/covers/japao-um-portal-para-consultar.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

O banco Sumitomo Mitsui Trust anunciou a 21 de dezembro que o seu portal Sumitomo Mitsui Trust Life Guide e sistemas associados sofreram acesso não autorizado e que informação de clientes pode ter sido exposta, segundo o ASCII.jp a 22 de dezembro e o Japanities no mesmo dia, citando o anúncio japonês. Os dados em causa chegam a cerca de 3,77 milhões de registos: uns 3,6 milhões de planos de reforma de contribuição definida e cerca de 170 mil pedidos de planos de poupança.

O banco disse que detetou o acesso não autorizado a 18 de dezembro e desligou o site afetado das redes externas, que a 19 de dezembro encontrou vestígios de que um terceiro tinha visto dados de clientes, e que investiga se os dados saíram. Indicou que os registos de reforma incluem nomes, datas de nascimento e números básicos de pensão, e que para cerca de 210 mil pessoas que recebem prestações os dados incluem também os montantes e os números das contas bancárias para onde são pagos. Os registos de poupança incluem nomes, datas de nascimento e montantes poupados, e em 850 casos o PIN do cartão de débito pode ter sido exposto. O banco disse que tomou medidas de proteção para contas cujo PIN pode ter sido exposto, que contacta diretamente os titulares, e que até ao anúncio não se confirmou qualquer uso indevido nem dano financeiro.

A notícia pode ler-se como um incidente grande ou como um incidente preciso, e a diferença entre as duas leituras merece uma pausa. Quem lê 3,77 milhões supõe que o risco está distribuído por igual, mas o risco real concentra-se em três campos pequenos: os números de conta de quem recebe prestações, os números básicos de pensão e o PIN de 850 cartões. O incidente grande não está nos números grandes mas nos campos que abrem dinheiro ou provam identidade.

A condição técnica que o tornou possível não é complexa: um portal onde o titular de uma reforma vê o saldo e submete um pedido de poupança, de modo que dados de identidade e dados financeiros se juntam num lugar a que o utilizador chega de fora. O erro estrutural é que um campo como o PIN de um cartão não deveria estar na base de dados de um portal de consulta, porque o portal precisa de mostrar um saldo, não de dispensar dinheiro. Estar onde não é necessário significa que qualquer falha nesse lugar se torna falha no dinheiro diretamente.

Quem está realmente exposto? O titular que recebe prestações, porque o seu número de conta e o montante da prestação são conhecidos de quem leu o registo, combinação usada numa mensagem de phishing convincente: somos o banco, há uma atualização dos seus dados de transferência. Depois os 850 titulares de cartão, porque o PIN com o número do cartão permite um levantamento antes de alguém ler um aviso. Para os restantes milhões o risco é de marketing e phishing, não de levantamento direto, o que não os torna seguros mas torna o seu risco diferente.

Quem pensa estar exposto e não está? Todo o cliente do banco que não usa este portal concreto. O portal diz respeito a membros de reformas de contribuição definida e a candidatos a planos de poupança, e o banco tem outros serviços não mencionados no anúncio. Confundir um banco cujo portal foi atacado com todas as contas do banco expostas prejudica mais a confiança do que o dinheiro e afasta as pessoas da ação correta.

A frase que merece mais atenção no anúncio é que não se confirmou qualquer dano financeiro. É uma frase sobre o tempo, não sobre segurança: significa que até 21 de dezembro não apareceu vestígio, não que não aparecerá. Em incidentes com PIN e números de conta, o vestígio costuma aparecer semanas depois, quando os dados são usados numa tentativa de levantamento ou transferência, e por isso a resposta correta não termina com o anúncio.

A decisão que um responsável de uma instituição financeira árabe deve tomar num caso semelhante resume-se a quatro pontos. Primeiro, separar os dados de movimento dos dados de visualização: o PIN e os números de conta completos não ficam num sistema a partir do qual se mostra um saldo. Segundo, determinar o que o portal não precisa e mascará-lo ou removê-lo, porque cada campo extra é uma obrigação permanente. Terceiro, vigiar padrões e não apenas incidentes: um terceiro a ver grandes volumes de dados em pouco tempo é um sinal visível antes da reclamação. Quarto, um plano de notificação que separe quem deve mudar um PIN hoje de quem deve vigiar a conta, porque um aviso geral único produz pânico ou indiferença.

Fica um ponto sobre o setor financeiro da região: muitos portais que permitem ver um saldo ou submeter um pedido guardam mais dados do que mostram, porque foram construídos sobre uma base de dados em vez de dois sistemas. A diferença não é um custo adicional grande mas uma decisão de conceção tomada antes do incidente, não depois.

O que não sabemos: se os dados saíram realmente, quantas pessoas os PIN abrangem após verificação, se foram usados e quem entrou. O banco disse que investiga, e essa é a resposta honesta nesta fase.

### Artigos relacionados

Emirados: o prazo dos SMS termina a 31 de dezembro, e o falsificador do remetente trabalhava a partir de um intermediário, não da rede

DIAS, o sistema interbancário grego: números fiscais e contas bancárias saíram, e a empresa chama à fuga limitada

KFC Japão: 17,45 milhões de contas sob investigação, e números de cartões pré-pagos saíram com os seus PIN
