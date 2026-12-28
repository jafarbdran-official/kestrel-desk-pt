---
title: "Ryanair: dados de meio milhão de passageiros vazaram por um provedor de pagamentos, e o risco não é o cartão, é a referência da reserva"
date: "2026-12-12"
category: "Vazamentos de dados"
slug: "ryanair-vazamento-500-mil-passageiros"
summary: "A Ryanair informou que uma falha em um provedor externo de serviços de pagamento, a APEXX, expôs os dados pessoais de cerca de 500 mil passageiros, incluindo nomes, dados de contato e números de referência da reserva. A companhia disse que nenhuma informação de pagamento foi afetada e que seus próprios sistemas de TI não foram comprometidos, segundo o The Irish Times e a Al Jazeera."
cover: "/assets/covers/ryanair-vazamento-500-mil-passageiros.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A empresa afirmou que trabalha de perto com a APEXX para entender a natureza e a extensão do incidente e avaliar o impacto sobre as pessoas, que está notificando todos os clientes afetados e que está aplicando medidas para proteger essas reservas contra interferência não autorizada. Acrescentou que a APEXX não está processando nenhum pagamento da Ryanair até a resolução completa do incidente.

A frase diante da qual vale parar não é o número de afetados, mas "proteger essas reservas contra interferência não autorizada". Muitos vão perguntar qual é o perigo se o cartão não foi roubado. A resposta é que o que vazou é a chave administrativa da reserva, não o meio de pagamento. Na maioria das companhias aéreas, uma reserva é gerenciada com uma referência curta mais um sobrenome, e quem tem as duas pode abrir a reserva, mudar um assento, um voo ou os dados de contato e, às vezes, pedir reembolso ou adicionar serviços. A referência da reserva é, na prática, uma senha, mas não é tratada como tal: é curta, permanente, nunca muda e é compartilhada por e-mail com todos ligados à viagem.

Isso não é teórico. Na maioria dos sites de companhias aéreas, digitar a referência e o sobrenome abre a página de gestão da reserva, de onde se mudam assentos e bagagem, se adicionam contatos e se pedem serviços pagos. Ali não se pede segundo fator, porque o projeto assume que quem tem a referência e o nome é o passageiro. Essa suposição era razoável quando a referência vinha impressa numa folha entregue em mãos; deixou de ser quando a referência passa por provedores de pagamento, intermediários e e-mail.

Como os dados vazados incluem nome, contato e referência de reserva juntos, um atacante não precisa adivinhar. Pode montar uma mensagem que pareça vir da companhia, com o nome do passageiro, a data do voo e a referência, e pedir que ele "confirme os dados de pagamento", "pague uma diferença de tarifa" ou "atualize as informações de viagem". Com esses dados, a mensagem de fraude soa menos como tentativa e mais como aviso oficial.

Isso produz a segunda camada de risco, que chega antes do próprio voo: um passageiro que sabe que seus dados vazaram fica mais disposto a colaborar com quem diz proteger sua reserva. As campanhas que seguem cada vazamento exploram exatamente isso, não só nos primeiros dias, mas semanas depois, quando as pessoas esqueceram o incidente e os dados vazados continuam válidos.

Ajuda separar quem está realmente exposto. Não todos que já voaram pela companhia, mas quem tem uma reserva atual ou recente feita pelo caminho de pagamento afetado. Os de maior risco são quem tem voo nas próximas semanas, quem reservou para outros (e por isso tem várias reservas em nomes de terceiros) e qualquer um que pagou por esse caminho e ainda não viajou. Quem viajou e tem a reserva encerrada está menos exposto, mas seus dados continuam no vazamento.

A reportagem da Al Jazeera acrescenta que outras empresas relataram incidentes semelhantes nos mesmos dias, o que sugere que não foi um erro isolado de um provedor, mas pressão sobre a própria camada de provedores de pagamento. Essa camada reúne uma mistura diferente de dados sensíveis: vê nomes, contatos e referências de pedido, pode ver parte dos dados do cartão e opera na junção de muitos sistemas que não controla.

A pergunta a fazer às companhias não é "fomos afetados", mas "o que a referência de reserva autoriza a quem a tem". Se a referência sozinha basta para mudar um voo ou pedir reembolso, então ela é uma credencial e deveria ser tratada como tal: verificação adicional para qualquer mudança sensível, aviso imediato ao passageiro de qualquer mudança e capacidade de reemitir a referência. São medidas técnicas simples, mas colidem com um velho hábito do setor de tratar a referência como informação e não como autoridade.

Há uma lição mais ampla sobre a cadeia de pagamentos. A companhia disse que seus próprios sistemas não foram comprometidos, o que provavelmente é verdade e não ajuda o passageiro. Do ponto de vista do viajante, os dados sobre ele estavam com um terceiro que trabalhava para a companhia, uma parte com quem não tinha relação nem forma de avaliar. Os pagamentos de viagem estão cheios dessas partes: gateways, provedores de serviços de viagem, intermediários de distribuição. Uma empresa grande agora é julgada pelo que faz nas suas bordas, não só nos próprios servidores.

O que um viajante afetado deveria fazer: nunca usar um link de mensagem que diga vir da companhia, abrir o aplicativo da companhia ou digitar o endereço à mão, revisar a reserva por conta própria, denunciar imediatamente qualquer mudança que não fez e recusar qualquer ligação que peça código de verificação ou dados de cartão. E se pagou por um caminho compartilhado com outras reservas, deveria revisar as faturas do cartão em vez de confiar no relato da companhia.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
