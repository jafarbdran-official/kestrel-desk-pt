---
title: "Frappe Cloud: agentes de inteligência artificial roubaram chaves de API de milhares de sites"
date: "2026-12-30T19:35:53+03:00"
category: "أمن الشركات"
slug: "frappe-cloud-ai-agents-api-keys"
summary: "A 23 de dezembro a Frappe, que opera a plataforma de alojamento Frappe Cloud, descobriu um incidente em que vulnerabilidades no seu software foram exploradas para aceder a sistemas internos, à sua infraestrutura na nuvem e a sites de clientes. No relatório a empresa diz que o ata"
cover: "/assets/covers/frappe-cloud-ai-agents-api-keys.webp"
tags: ["Frappe Cloud", "chaves de API", "agentes de IA", "alojamento partilhado", "rotação de chaves", "incidente", "programadores"]
---

A 23 de dezembro a Frappe, que opera a plataforma de alojamento Frappe Cloud, descobriu um incidente em que vulnerabilidades no seu software foram exploradas para aceder a sistemas internos, à sua infraestrutura na nuvem e a sites de clientes. No relatório a empresa diz que o atacante recolheu informação sensível, incluindo credenciais guardadas nos sites dos clientes, que o incidente está contido, e pede a todos os clientes que tratem o seu site como afetado e concluam as medidas de segurança mesmo sem atividade estranha.

O objetivo declarado não é habitual. A empresa escreve que o fim principal parece ter sido descobrir, extrair e explorar chaves de interface de programação, sobretudo de fornecedores de modelos de linguagem como a OpenAI e a Anthropic. Acrescenta que o ataque foi muito automatizado e que os seus achados indicam que foi em grande parte conduzido por agentes de inteligência artificial, sem identificar os responsáveis.

Esse detalhe merece atenção. O roubo não procura registos de clientes nem ficheiros financeiros mas tokens que se consomem ao minuto. Uma chave roubada significa uma fatura no fim do mês, uso de modelos que pode ser caro e, por vezes, pedidos feitos com a sua conta. Num ambiente onde os programadores guardam chaves em ficheiros de configuração, a chave está a uma consulta de distância.

A lista do que ficou exposto mostra a escala: credenciais em site_config.json, variáveis de ambiente, palavras-passe, chaves, segredos e tokens dentro dos sites, a chave de cifra que protege as restantes credenciais, tokens do GitHub ligados à plataforma e credenciais de integrações externas, incluindo fornecedores de IA, gateways de pagamento, e-mail e armazenamento na nuvem.

Num número limitado de sites a empresa encontrou atividade adicional: inícios de sessão não autorizados, criação de novas chaves de API e scripts acrescentados no servidor. Este último sinal é o mais grave, porque um script no servidor pode continuar a funcionar depois do incidente e depois de rodar as chaves.

A condição técnica foi a natureza do alojamento partilhado. Uma plataforma gere milhares de sites, cada site tem o seu ficheiro de configuração, e a plataforma tem de ler esses ficheiros para os executar. Quem entra na camada de controlo não precisa de atacar cada site em separado, mas lê o que a plataforma executa. Por isso a empresa diz que o atacante varreu bases de dados de sites em várias regiões e pede a todos que rodem chaves, não só aos confirmados.

Quem pensa estar fora de alcance? O dono de uma loja pequena ou de um site informativo numa plataforma pronta, que acha que os seus dados não valem nada. O que vale não são os dados mas as chaves: uma chave de modelo de IA, uma de gateway de pagamento, um token de armazenamento ou uma conta de e-mail usada para enviar faturas.

A decisão para um programador ou administrador é concreta. Primeiro, tratar cada segredo do ficheiro de configuração como exposto e começar a rotação pelo mais valioso: chaves de IA, gateways de pagamento, tokens do GitHub e contas de e-mail. Segundo, rever os registos de acesso de qualquer conta ligada ao site e procurar chaves criadas nesse período que não criou. Terceiro, inspecionar os scripts do servidor, porque é aí que o atacante deixa uma porta traseira. Quarto, rever as faturas, porque o primeiro rasto de uma chave de IA roubada pode aparecer no consumo e não no registo de segurança.

A lição mais ampla é que as chaves de programação passaram a ser ativos como o dinheiro, mas ninguém as guarda num cofre. Vivem em ficheiros, são copiadas em variáveis de ambiente, partilhadas em conversas e esquecidas em repositórios. Quem constrói uma plataforma de alojamento sabe que essas chaves são o que um atacante levará primeiro, porque são mais fáceis de vender do que dados de clientes.
