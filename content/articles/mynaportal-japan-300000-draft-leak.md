---
title: "Japão: dados de 300 mil pessoas vazam do Mynaportal e a maioria são pedidos nunca submetidos"
date: "2026-12-27"
category: "Vazamentos de dados"
slug: "mynaportal-japan-300000-draft-leak"
summary: "A Agência Digital do Japão anunciou a 25 de dezembro que os dados de cerca de 300 mil pessoas podem ter vazado do portal governamental Mynaportal, após acesso não autorizado ao sistema de pedidos online e ao serviço de balcão único para constituição de empresas."
cover: "/assets/covers/mynaportal-japan-300000-draft-leak.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

O detalhe que merece uma pausa é a origem dos dados vazados. A agência diz que o que pode ter vazado é parte dos dados de pedidos de serviços municipais e de constituição de empresas, concretamente «quando o pedido foi interrompido sem ser concluído». Ou seja, dados que os titulares introduziram e depois abandonaram, fecharam a página ou não concluíram no último passo, ficaram guardados no servidor, e o terceiro não autorizado chegou a eles.

Os números publicados: cerca de 300 mil nomes e moradas, o número de identidade nacional My Number de cerca de 9 mil pessoas e um número de conta bancária de cerca de 11 mil, com emails e telefones ainda em contagem. Referiu que informações como o valor do depósito não vazaram e que as contas para receber dinheiro público não foram afetadas.

Vale a pena ler estes números em contexto: há cerca de 87 milhões de pessoas registadas no sistema, segundo a Agence France-Presse citando o ministro da Transformação Digital, Toshiharu Furukawa, pelo que os afetados são uma parte pequena de uma base enorme. Isso não diminui o incidente, mas mostra que o dano não está no volume e sim no tipo de campo: um número de identidade nacional e uma conta bancária num processo que nunca foi concluído.

A condição técnica aqui não é uma vulnerabilidade obscura mas uma decisão de conceção. O sistema guarda o rascunho do pedido no servidor para que o utilizador volte a ele, o que em si é uma vantagem. O problema é que o rascunho contém campos sensíveis, o número de identidade e o número de conta, e que o prazo de conservação não depende nem da vontade do titular nem de uma necessidade real. Um atacante não precisa de entrar na base central se caminhos antigos abertos transportarem as mesmas cópias.

O que não foi atingido é a parte tranquilizadora do comunicado: o portal, o sistema do cartão de seguro de saúde e o sistema de informação fiscal e de pensões não foram comprometidos segundo a agência, e a separação de rede entre o sistema de pedidos e esses sistemas aparece no diagrama publicado. Isso significa que a conceção segmentada limitou a propagação e que o que cedeu foi a camada frontal e os pedidos.

Quem está realmente exposto? Três tipos. O requerente que não terminou: os seus dados estão guardados sem o seu conhecimento e pode não saber que está afetado porque, do seu ponto de vista, nada foi submetido. O que concluiu: os seus dados estão no sistema principal e o risco é menor enquanto a proteção lá se mantiver. E a autarquia que recebe os pedidos: os dados foram recolhidos em seu nome e o dano aparece na confiança do público nos seus serviços, não apenas nos seus sistemas.

Um passo prático para qualquer afetado: os dados vazados não permitem extrair processos fiscais ou de pensões apenas com o número de identidade, segundo a agência, mas permitem um email convincente que se faz passar pela agência. A agência disse claramente que não pede palavras-passe nem dados de cartões por email ou telefone, e essa frase é a que deve recordar quem receber uma chamada a pedir «atualizar os dados».

A decisão de que um responsável de um serviço público digital precisa cabe em cinco pontos. Primeiro: guardamos campos sensíveis nos rascunhos de pedidos ou recolhemo-los só no último passo, quando o pedido está completo, porque um campo não guardado não pode vazar. Segundo: temos prazo de eliminação para rascunhos abandonados, 24 horas ou sete dias, ou ficam para sempre. Terceiro: o caminho frontal está isolado das bases sensíveis, ou basta uma consulta para lá chegar. Quarto: monitorizamos anomalias nos pedidos, porque vários erros num só dia foram um sinal disponível antes de o ataque ser descoberto. Quinto: notificamos os realmente afetados e os que não sabem que estão, porque a notificação inclui alguém que acredita nunca ter submetido nada.

Uma dimensão disto diz respeito à região árabe mais do que ao Japão: muitos governos árabes passaram serviços para portais unificados nos últimos anos, muitos desses portais guardam rascunhos de pedidos e muitos recolhem o número de identidade no primeiro passo, antes de verificar se o pedido é sequer elegível. A pergunta que o Mynaportal coloca é: sabemos quantos rascunhos abandonados com números de identidade estão agora nos nossos servidores, e quem lhes pode chegar.

E devemos dizer o que o comunicado não diz: a agência não explicou como o atacante entrou, quem era, nem se foi uma vulnerabilidade conhecida ou credenciais roubadas. O comunicado cita uma investigação em curso e promete atualizações, sem número final de afetados. O que está estabelecido é que os serviços estão parados desde 19 de dezembro, que a admissão veio seis dias depois da paragem e que os números publicados são preliminares.

A lição para além do Japão: o pior de um vazamento não é o que foi roubado mas o que foi guardado sem razão. Um pedido nunca submetido não é um registo público e não deve ser tratado como tal.
