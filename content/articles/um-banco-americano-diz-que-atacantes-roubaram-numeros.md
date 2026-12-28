---
title: "Um banco americano diz que atacantes roubaram números de seguro social de clientes após se passarem por funcionários e depois exigiram dinheiro"
date: "2026-12-14"
category: "Vazamentos de dados"
slug: "um-banco-americano-diz-que-atacantes-roubaram-numeros"
summary: "A International Bancshares Corporation, controladora do International Bank of Commerce, disse que hackers roubaram números de seguro social e dados de contas de um grande número de clientes, e que o incidente foi descoberto em 26 de novembro depois que um ator de ameaça contatou a empresa alegando ter esses dados e exigindo dinheiro para não publicá-los."
cover: "/assets/covers/um-banco-americano-diz-que-atacantes-roubaram-numeros.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A International Bancshares Corporation, controladora do International Bank of Commerce, disse que hackers roubaram números de seguro social e dados de contas de um grande número de clientes, e que o incidente foi descoberto em 26 de novembro depois que um ator de ameaça contatou a empresa alegando ter esses dados e exigindo dinheiro para não publicá-los. A companhia registrou comunicado na SEC, noticiado pelo The Record e pelo BreachNews.

Segundo o comunicado, o incidente "resultou das táticas sofisticadas de engenharia social do ator de ameaça, incluindo a personificação de pessoal da companhia em comunicações com um funcionário na tentativa de obter acesso não autorizado a informações do banco e de clientes". Essa frase é a parte mais importante da história, porque significa que o ataque não começou com falha de servidor nem senha roubada, mas com uma ligação ou mensagem que parecia vir de um colega.

A investigação concluiu que o atacante não chegou aos fundos dos clientes, mas encontrou um caminho para uma conta de nuvem externa com registros bancários, e exfiltrou dados em 25 e 26 de novembro. Os dados roubados incluem nomes, números de conta, endereços, números de seguro social e documentos oficiais de identidade.

A empresa disse acreditar que o ator de ameaça não tem mais acesso à conta de nuvem externa nem capacidade de chegar a informações bancárias pelos meios usados no incidente. Afirmou ter contatado as autoridades federais e decidido notificar a SEC após concluir que o incidente teria consequências legais, financeiras e de reputação. Nenhum grupo de hackers reivindicou a autoria.

Um detalhe merece atenção: o comunicado fala de uma "conta de nuvem externa", ou seja, os registros não estavam na rede central do banco, mas num ambiente de nuvem separado. Essa arquitetura é comum porque facilita e barateia o trabalho, mas cria uma superfície adicional que nem sempre é vigiada com o mesmo rigor do sistema central. Um atacante que falha contra o núcleo pode ter sucesso contra a cópia colocada em outro lugar.

Também ajuda entender por que os bancos guardam esses campos. Um número de seguro social é exigido por lei nos Estados Unidos para abrir conta e declarar impostos, e o número da conta é necessário para cada transferência. O banco não pode operar sem esses dados, e o erro não está em tê-los, mas em uma parte externa ter chegado a eles por uma conta de nuvem que carregava uma cópia. Esse ponto se repete em incidentes financeiros: backups, cópias analíticas e cópias em nuvem costumam ser tratados como menos sensíveis que o original, embora contenham os mesmos dados.

A lista roubada é exatamente o que a fraude de identidade financeira usa: um nome, um endereço, um número de conta, um número de seguro social e um documento de identidade. Um número de seguro social americano só é trocado em casos raros e acompanha o titular por toda a vida, o que torna seu vazamento mais perigoso que um cartão que pode ser cancelado. Com o número da conta e o endereço, um fraudador consegue montar uma ligação convincente com o banco ou com outro órgão que peça verificação.

O momento também merece uma pausa. O incidente foi descoberto em 26 de novembro e o comunicado regulatório veio em 8 de dezembro, cerca de duas semanas depois. A empresa diz ter notificado após concluir que o incidente tinha consequências relevantes, o critério habitual de divulgação. Mas a distância entre o dia da descoberta e o dia do anúncio é a distância em que clientes ficam expostos sem saber, sem poder trocar uma senha, acompanhar uma conta ou congelar o crédito.

O padrão escolhido pelo atacante também merece atenção: roubo, depois exigência de dinheiro em troca de silêncio, depois comunicado regulatório. É extorsão sem criptografia, e é mais barata que ransomware porque não exige interromper sistema nenhum e não deixa rastro operacional que empurre a empresa a reagir rápido. Uma instituição que se recusa a pagar tem duas opções: divulgar e absorver o custo, ou esperar. Esta empresa escolheu divulgar.

Ajuda saber que "engenharia social" não é uma expressão vaga que isenta a tecnologia. Ela descreve um ataque preciso que começa com uma ligação que parece vir de dentro, e depende de conhecer nomes de funcionários e procedimentos da empresa. A defesa não é firewall, mas procedimentos de verificação que não ficam a critério do funcionário: um pedido que não pode ser executado por um único canal, confirmação por um número conhecido de antemão e menos permissões para as pessoas que podem ser personificadas.

Para clientes, o primeiro passo é acompanhar extratos e relatórios de crédito, congelar o crédito onde o estado permite e desconfiar de qualquer ligação que peça confirmação de dados ou código de verificação. Também é prático ativar alertas instantâneos para cada movimento de conta e revisar os contatos cadastrados no banco, porque um fraudador com número e endereço costuma tentar trocar o canal de contato antes de pedir qualquer coisa. Acima de tudo, não trate o nome de quem liga como prova: o número na tela hoje é tão falsificável quanto o nome.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
