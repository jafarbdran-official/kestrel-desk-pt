---
title: "O botão «continuar sem aceitar» que não trava nada: sete milhões de euros à Fnac Darty"
date: "2026-12-20"
category: "Privacidade"
slug: "o-botao-continuar-sem-aceitar-que-nao-trava-nada-sete"
summary: "A 22 de outubro passado, a autoridade francesa de proteção de dados, a CNIL, aplicou uma multa de sete milhões de euros às empresas Fnac Darty Participations et Services e Fnac Direct, seis milhões à primeira e um à segunda, por violação das regras de rastreamento na sua aplicação móvel, e publicou a decisão a 29 do mesmo mês, segundo o seu comunicado oficial e uma análise do centro jurídico iridik publicada a 18 de…"
cover: "/assets/covers/o-botao-continuar-sem-aceitar-que-nao-trava-nada-sete.webp"
tags: ["Tecnologia", "Privacidade"]
---

A 22 de outubro passado, a autoridade francesa de proteção de dados, a CNIL, aplicou uma multa de sete milhões de euros às empresas Fnac Darty Participations et Services e Fnac Direct, seis milhões à primeira e um à segunda, por violação das regras de rastreamento na sua aplicação móvel, e publicou a decisão a 29 do mesmo mês, segundo o seu comunicado oficial e uma análise do centro jurídico iridik publicada a 18 de dezembro.

O facto descrito na decisão é simples e inquietante ao mesmo tempo. Após uma queixa da associação None of Your Business, a autoridade inspecionou em março de 2024 a aplicação móvel e concluiu que a aplicação usava um rastreador a que os utilizadores não tinham consentido, e que recolhia o histórico de navegação, o histórico de pesquisa e o histórico de compras para mostrar recomendações de produtos e treinar o algoritmo de recomendação. E mais importante: eram enviados pedidos através de uma interface de programação para um domínio de um terceiro, com um identificador que a Fnac atribuiu ao utilizador e informação sobre a sua atividade, incluindo os produtos que viu.

A frase que define o tipo de violação é que isso aconteceu «mesmo depois de clicar no botão continuar sem aceitar». Ou seja, a aplicação ofereceu ao utilizador uma opção, registou a sua escolha e depois agiu como se ela não tivesse acontecido. É mais grave do que a ausência de opção, porque a opção dá ao utilizador uma sensação de controlo que nada sustenta, e faz a recolha de dados parecer consentida.

A condição técnica que o permitiu é a separação entre a interface e o pedido. O botão está na camada de apresentação, o pedido sai de outra camada, e nada obriga a segunda a ler a decisão da primeira. Quando o estado do consentimento não é guardado num só lugar que leia todo aquele que envia um pedido, o consentimento torna-se uma forma no ecrã e não uma restrição no sistema. Foi isso que a autoridade descreveu como ignorar a escolha expressa.

A autoridade rejeitou dois argumentos das empresas. O primeiro, que consideravam o rastreador uma ajuda à navegação necessária ao serviço; a autoridade respondeu que um rastreador com várias finalidades não está isento do consentimento salvo se nenhuma das suas finalidades precisar dele, e que os produtos «semelhantes» estavam misturados com outras finalidades num só rastreador. O segundo, que o quadro legal era complexo e que a recomendação da autoridade sobre aplicações saiu em setembro de 2024, enquanto a inspeção foi em março de 2024; a autoridade respondeu que a sua doutrina sobre rastreadores remonta a 2013 e 2020, e que a violação não é nova.

As empresas acrescentaram que cooperaram com a autoridade e que desativaram a ferramenta em disputa a 19 e 20 de dezembro de 2024, substituindo-a por uma nova em janeiro de 2025. A autoridade não aceitou isso como motivo de isenção da sanção, e disse que a conformidade depois de uma violação clara não apaga a violação, e que as empresas não provaram que a nova ferramenta recolhe o consentimento onde deve. Por isso a autoridade acrescentou uma sanção pecuniária compulsória: as empresas devem provar no mês seguinte à notificação da decisão que a nova ferramenta respeita o consentimento, ou pagam 10 000 euros por cada dia de atraso.

Essa multa diária é a parte que merece atenção, porque muda a natureza da sanção. A multa fixa paga-se e esquece-se, e a multa diária torna o não provar mais caro do que reparar, e desloca o ónus para a empresa: não é a autoridade que tem de provar que a ferramenta é má, mas a empresa que tem de provar que é boa.

A decisão surgiu também num contexto mais amplo que merece referência, porque lê-la sozinha induz em erro. Segundo a análise, a autoridade francesa emitiu 21 sanções ligadas a rastreadores em 2025, cerca de um quarto do total das suas sanções, o que significa que é um campo de intervenção constante e não um caso isolado. Em outubro de 2026 o Conselho da União Europeia adotou uma posição que mantém a regulação dos rastreadores na diretiva sobre privacidade eletrónica, com alargamento de exceções e um prazo de quatro meses antes de qualquer novo pedido após uma recusa. Em novembro de 2026 a Comissão propôs uma «lei da justiça digital» que proíbe expressamente as interfaces enganosas, o que pode levar as barras de consentimento ao direito do consumo.

Isso significa que o que a autoridade francesa sancionou em outubro não é uma regra antiga que se esquece, mas uma regra que a Europa tende a endurecer de outro ângulo. E a regra em si pode formular-se numa frase: a recusa deve ser respeitada e não apenas mostrada.

A decisão de que um responsável de produto numa aplicação ou num site precisa resume-se a quatro passos. O primeiro: que o estado do consentimento seja um único valor que leia cada componente que envia um pedido, e não um botão no ecrã. O segundo: testar o estado a sério: quem testa carrega em «recusar» e depois observa o tráfego de rede, porque o único teste honesto é o que sai do dispositivo. O terceiro: não misturar várias finalidades num só rastreador, porque a mistura anula a isenção para todas as finalidades. O quarto: documentar a reparação com provas, porque os reguladores pedem demonstração e não promessa.

O grupo que acredita estar a salvo é a aplicação que mostra uma barra de consentimento «para cumprir a forma»: botão de aceitar claro, botão de recusar mais pequeno e texto longo. A decisão diz que o que se mede não é a forma mas o comportamento seguinte. E a barra que parece equilibrada e tem atrás um rastreador que não lê a decisão é pior do que uma barra má, porque recolhe os dados e finge respeitar ao mesmo tempo.

O que não se sabe: se as empresas recorreram, se provaram no mês fixado que a nova ferramenta respeita o consentimento, e se a multa diária será aplicada. O que está estabelecido é que um rastreador enviou dados a um terceiro depois da recusa do utilizador, que a autoridade rejeitou os argumentos de «necessidade do serviço» e «complexidade do quadro», que a sanção é de sete milhões de euros com ameaça diária, e que o critério com que a autoridade medirá os outros é o que sai do dispositivo depois de carregar em recusar.

Mais neste site: os três milhões de avisos da Ohio Health, a multa de 2,7 milhões a uma empresa de entregas e a multa ao conselho de saúde escocês.

Também em árabe: النسخة العربية.
