---
title: "Uma ferramenta de análise que transportava um processo clínico: a violação da Leafwell começa numa cópia fora dos controlos do processo clínico"
date: "2026-12-20"
category: "Vazamentos de dados"
slug: "uma-ferramenta-de-analise-que-transportava-um-processo"
summary: "A 18 de dezembro, a Leafwell disse num comunicado divulgado pela PR Newswire que começou a notificar as pessoas afetadas por um incidente de segurança, depois de descobrir a 10 de setembro que um terceiro não autorizado tinha explorado uma vulnerabilidade no Metabase, uma aplicação de análise de dados de um fornecedor externo que a empresa usa nas suas operações."
cover: "/assets/covers/uma-ferramenta-de-analise-que-transportava-um-processo.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A 18 de dezembro, a Leafwell disse num comunicado divulgado pela PR Newswire que começou a notificar as pessoas afetadas por um incidente de segurança, depois de descobrir a 10 de setembro que um terceiro não autorizado tinha explorado uma vulnerabilidade no Metabase, uma aplicação de análise de dados de um fornecedor externo que a empresa usa nas suas operações. A investigação mostrou que o terceiro não autorizado obteve dados do ambiente Metabase da Leafwell a 10 de agosto, e que a 19 de outubro a empresa determinou que esses dados continham informação pessoal e informação de saúde protegida.

A Leafwell não gere clínicas com o seu próprio nome; presta serviços administrativos e tecnológicos a consultórios que operam com outros nomes, e o comunicado nomeou três deles. Esse detalhe importa porque o paciente que recebe o aviso pode nunca ter ouvido falar da Leafwell, pode ter tratado com um consultório pequeno com um nome local, e pode supor que os seus dados estão só ali. O grupo que pensa estar longe porque não conhece a empresa é o primeiro que devia ler o comunicado.

O segundo grupo é o que supõe que o processo clínico está fechado no sistema do hospital. As ferramentas de análise não são decoração administrativa; precisam de ler diretamente das bases de dados do negócio para produzir os seus relatórios, o que significa que têm uma conta com acesso de leitura a dados de pacientes. Quando a ferramenta é comprometida, não é necessariamente o original que é atingido mas a cópia construída para os relatórios, e essa cópia normalmente não está sujeita aos mesmos controlos que o processo clínico, nem ao mesmo registo de acessos, nem à mesma avaliação de impacto sobre a privacidade.

O comunicado disse que a informação potencialmente afetada inclui nomes, datas de nascimento, números de segurança social, números de carta de condução, informação médica, endereços de email e palavras-passe de contas. A presença de palavras-passe merece uma pausa, porque muda o tipo de incidente: de identidade roubada para acesso roubado. Quem obtém a palavra-passe de uma conta num sistema de saúde pode não precisar de se fazer passar pelo paciente; pode entrar como ele, e esse é um dano diferente que a monitorização de crédito não cobre.

O comunicado acrescentou que a empresa comunicou o incidente às autoridades federais, reforçou a segurança no seu ambiente Metabase, começou a notificar a 17 de dezembro por email ou correio, e oferece monitorização de crédito e assistência contra fraude através da TransUnion a quem teve números de segurança social ou de carta de condução envolvidos, com um centro de chamadas dedicado.

Segundo uma revisão das notificações entregues aos procuradores-gerais de vários estados dos EUA, o número de afetados chegou a 441 079 pessoas, incluindo 42 511 no Massachusetts e 9 200 no Texas, e as notificações mencionam também números de passaporte e moradas postais, com a janela da violação registada entre 10 e 11 de agosto. São as notificações oficiais e não o comunicado, e a diferença entre as duas fontes deve ser dita, porque a empresa não anunciou qualquer número no seu comunicado.

A cronologia é a parte mais importante deste incidente: violação a 10 de agosto, descoberta a 10 de setembro, determinação de que os dados incluíam informação de saúde a 19 de outubro, notificação a 17 de dezembro. São cerca de 129 dias entre a janela da violação e a data de notificação em algumas notificações. O período não é prova de negligência, porque rever dados misturados leva tempo, mas significa que os pacientes viveram quatro meses sem saber que os seus processos estavam noutro sítio.

A decisão de que um paciente afetado precisa resume-se a três passos. Primeiro, entender o que foi realmente exposto: nome, data de nascimento, número de segurança social e informação médica, uma combinação suficiente para se fazer passar por alguém em qualquer consultório novo. Segundo, pedir ao prestador que usa um registo da sua informação médica, para confirmar que não há visitas nem receitas que não pediu, porque essa é a única deteção real do roubo de identidade médica. Terceiro, mudar a palavra-passe se tiver conta em qualquer portal de saúde ligado, e usar uma diferente para cada, porque a própria lista diz que as palavras-passe estavam nos dados.

A decisão de que um responsável de segurança numa organização de saúde maior precisa é mais difícil. Tem de inventariar toda a ferramenta de análise ou relatórios que tenha uma conta de leitura sobre dados de pacientes, e perguntar de cada uma: precisa mesmo de nomes e números de segurança social, ou bastam identificadores pseudónimos? E tem de determinar quem vigia o registo de acessos dessa ferramenta, porque uma ferramenta que ninguém vigia torna-se uma segunda cópia do processo clínico sem a proteção do processo clínico.

Há uma lição sobre a natureza da falha. O comunicado diz que a vulnerabilidade estava no Metabase, e não dá o seu número, a sua versão nem a forma de exploração. Essa omissão não é um detalhe jornalístico mas um problema prático para todas as outras organizações que usem a mesma ferramenta: quem lê o comunicado não pode saber se está exposto, que versão corrigir ou o que procurar nos seus registos. Uma empresa que publica um comunicado sem esses detalhes protege a sua reputação e não o setor.

O segundo grupo esquecido são os consultórios pequenos que contrataram a empresa. Não têm equipa de segurança, não sabem que uma ferramenta de análise pode transportar processos de pacientes, e não participaram numa decisão técnica tomada noutra empresa. Quando a violação acontece, o paciente fica entre um consultório que diz que o responsável é o fornecedor e um fornecedor que diz que o consultório é o responsável pelo tratamento.

O ângulo da notificação merece uma pausa. O comunicado saiu a 18, a notificação começou a 17 e as notificações estatais apareceram no mesmo dia. É preciso do ponto de vista da conformidade, mas também significa que o aviso chegou às pessoas antes de elas saberem se os seus dados tinham sido usados, porque a empresa disse que não tem razão para crer que a informação tenha sido usada indevidamente. É uma formulação legalmente correta e praticamente de pouca utilidade.

O que continua desconhecido deve ser dito: que vulnerabilidade do Metabase foi explorada, se as palavras-passe divulgadas foram usadas, quantos consultórios foram realmente afetados e se os reguladores vão abrir um inquérito ao atraso na notificação. O que está estabelecido é que uma ferramenta de análise numa empresa de serviços administrativos transportava números de segurança social, processos de pacientes e palavras-passe, que a intrusão durou pelo menos um dia, e que o caminho da violação ao aviso levou quatro meses.

Mais neste site: a Quest Diagnostics e 2,45 milhões, Bunnings e setenta mil registos e o contrato que terminou em outubro.

Também em árabe: النسخة العربية · e em inglês: English version.
