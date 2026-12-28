---
title: "Uma chamada do «suporte informático»: como um intruso entrou no governo da Nova Escócia"
date: "2026-12-18"
category: "Ransomware"
slug: "uma-chamada-do-suporte-informatico-como-um-intruso"
summary: "A 17 de dezembro o governo da província canadiana da Nova Escócia publicou um comunicado dizendo que uma parte não autorizada se fez passar por pessoal de suporte informático e convenceu um funcionário do setor público a clicar numa ligação, obtendo acesso a um sistema interno do governo."
cover: "/assets/covers/uma-chamada-do-suporte-informatico-como-um-intruso.webp"
tags: ["Tecnologia", "Ransomware"]
---

A 17 de dezembro o governo da província canadiana da Nova Escócia publicou um comunicado dizendo que uma parte não autorizada se fez passar por pessoal de suporte informático e convenceu um funcionário do setor público a clicar numa ligação, obtendo acesso a um sistema interno do governo. O comunicado diz que foi erro humano, que as equipas de cibersegurança do governo responderam, investigaram e contiveram a intrusão, e que o método usado para obter acesso já foi fechado.

O comunicado diz que, segundo a investigação até à data, não foram levados dados pessoais, incluindo dados de saúde, e que os documentos acedidos eram dados operacionais do governo. Mas acrescenta que a Nova Scotia Health e a IWK Health trabalham com o governo e especialistas em cibersegurança para determinar se dados de saúde foram consultados ou copiados, e que, se a investigação concluir que houve compromisso de dados de saúde pessoais, os afetados serão avisados o mais depressa possível.

A linha mais importante diz respeito ao atacante: «Pessoas que afirmam representar um grupo de ransomware contactaram o governo. A Província leva as suas alegações a sério, e fazem parte da investigação. O governo não negoceia com atores de ransomware». O comunicado nota que o departamento trabalhou com o Centro Canadiano de Cibersegurança e que o incidente foi comunicado à polícia regional de Halifax.

Não foi um exploit de dia zero nem uma falha num programa. Alguém contactou um funcionário do governo, disse ser do suporte informático e convenceu-o a clicar numa ligação. A técnica é a imitação do serviço de apoio, e é das mais eficazes do mundo porque não ataca um dispositivo mas um hábito: o funcionário que aprendeu a colaborar com a informática, a abrir o que ela envia e a seguir instruções.

Como o governo lhe chama erro humano, o primeiro impulso é culpar o funcionário. A culpa não é análise. A pergunta certa é como um exterior conseguiu convencer um funcionário de que era do suporte informático. A resposta costuma estar em três falhas de procedimento: não há forma padrão de verificar a identidade de quem liga antes de um pedido, é permitido que uma ligação externa abra uma página de login interna, e há autenticação insuficiente na conta alcançada.

Primeiro, verificar a identidade antes do suporte. Qualquer organização que receba uma chamada do «suporte informático» precisa de um procedimento conhecido: um número interno para devolver a chamada, uma referência de ticket, um pedido do autenticador. O procedimento tem de ser escrito e ensinado, não improvisado pelo funcionário.

Segundo, ligações que abrem páginas de login. Quando um funcionário clica numa ligação que abre uma página de acesso parecida com a da organização, a palavra-passe sai. A resposta não é só «não cliques em ligações» mas um início de sessão resistente a phishing: chaves de segurança físicas ou padrões FIDO, que não enviam um segredo que um site falso possa capturar.

Terceiro, separação de redes. O governo diz que os dados alcançados eram operacionais, e que agora verifica se dados de saúde foram tocados. Isso implica que o acesso de um sistema administrativo aos sistemas de saúde ou não está totalmente cortado ou ainda não é compreendido. Em qualquer governo deve haver uma fronteira entre a rede administrativa e os sistemas de saúde, atravessada apenas com permissões concretas e registadas.

### Transparência: o que o comunicado fez bem e o que chegou tarde

O comunicado é bom num ponto: separa o conhecido do desconhecido, não diz «sem risco» mas «nenhum dado pessoal levado segundo a investigação até à data», e explica o que acontecerá se a conclusão mudar. É a forma correta de tratar um incidente que não terminou.

Mas chegou a 17 de dezembro, e o acesso ocorreu a 30 de novembro. Dezassete dias entre a intrusão e o comunicado público. Parte desse tempo é necessária para conter e investigar, mas outra parte pode ser cortada com um comunicado inicial curto: houve um incidente, estamos a trabalhar, publicaremos o que soubermos. Um cidadão que lê sobre um incidente dezassete dias depois tem direito a perguntar o que se passou entretanto.

### «Não negociamos»: uma decisão correta que precisa de explicação

O governo dizer que não negoceia com atores de ransomware é política padrão em muitos organismos públicos, e é lógico: pagar não garante apagamento e incentiva ataques noutros lugares. Mas anunciá-lo exige uma explicação do que acontece em vez disso: há plano de recuperação a partir de cópias de segurança, quanto tempo levará a restaurar serviços, e os potencialmente afetados foram avisados com antecedência para vigiarem as contas?

Uma pergunta que o comunicado não responde: o grupo que contactou o governo apresentou alguma prova de que está dentro dos sistemas? A alegação de um grupo de ransomware não é prova, e o contacto não significa que existam dados roubados. O governo trata a alegação como parte da investigação, o que é correto, mas o público deve entender que «um grupo de ransomware diz» não é «roubaram dados».

### O que os organismos públicos da região devem fazer

A região atravessa uma transformação digital ampla dos serviços públicos, e o que aconteceu na Nova Escócia repete-se palavra por palavra em árabe: alguém liga, diz que é do suporte técnico do ministério e pede a um funcionário para abrir uma ligação e atualizar os dados. Quatro passos cortam o risco: um procedimento padrão para verificar a identidade de quem liga, chaves de acesso resistentes a phishing para todo o pessoal, limites de permissão claros entre sistemas administrativos e serviços sensíveis, e um primeiro comunicado pronto a publicar em 24 horas. Um Estado que espera duas semanas para dizer que algo aconteceu perde uma confiança que teria mantido com duas frases.

Mais neste site: a Proteção Avançada da Google, o Redmi Note 18 e o Galaxy S26 Defence.

Também em árabe: النسخة العربية · e em inglês: English version.
