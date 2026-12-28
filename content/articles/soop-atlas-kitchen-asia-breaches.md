---
title: "Duas fugas de dados na Ásia: a SOOP relata 668 membros expostos por injeção de SQL e a Atlas Kitchen avisa clientes em Singapura"
date: "2026-12-10"
category: "Vazamentos de dados"
slug: "soop-atlas-kitchen-asia-breaches"
summary: "Duas plataformas asiáticas revelaram esta semana fugas de dados de utilizadores: a plataforma sul-coreana de transmissão em direto SOOP e a plataforma singapurense de gestão de restaurantes Atlas Kitchen."
cover: "/assets/covers/soop-atlas-kitchen-asia-breaches.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

Duas plataformas asiáticas revelaram esta semana fugas de dados de utilizadores: a plataforma sul-coreana de transmissão em direto SOOP e a plataforma singapurense de gestão de restaurantes Atlas Kitchen. Ambas são menores do que os incidentes das últimas semanas, mas partilham uma lição: dados de encomendas e de contas, mesmo sem cartões nem palavras-passe, bastam para construir uma mensagem fraudulenta convincente. Tudo o que se segue é atribuído às fontes indicadas no fim, e cada incidente é apresentado tal como a própria empresa o descreveu.

### SOOP: uma falha na função de parceiros

A SOOP, antiga AfreecaTV, disse a 9 de dezembro, quarta-feira, que um atacante externo entrou na sua base de dados através de uma falha de injeção de SQL na função de gestão de parceiros da Soop Store, o seu serviço de merchandising. Segundo a Chosunbiz, 668 membros foram afetados. A Aju Press diz que o atacante entrou por volta das 8h de domingo, 6 de dezembro, e a Chosunbiz indica a mesma data. A empresa diz que descobriu a fuga por volta das 15h do mesmo dia, corrigiu a falha, bloqueou os endereços IP usados no ataque e revogou os tokens roubados. Segundo a Chosunbiz, comunicou o incidente à Agência de Internet e Segurança da Coreia poucos minutos depois da meia-noite de 7 de dezembro e enviou um e-mail a cada utilizador afetado.

A injeção de SQL é um ataque antigo e conhecido: o atacante introduz comandos de base de dados através de um campo que não valida o que recebe, e a base de dados executa-os como se fossem legítimos.

Segundo ambos os jornais, os dados roubados incluíam identificadores de utilizador, alguns registos de acumulação e utilização de pontos, históricos de encomendas da loja e montantes de pagamento, e tokens de autenticação que ligam a conta a serviços externos. A empresa afirma que não incluíam números de identificação de residente, dados de pagamento como números de cartão e de conta bancária, moradas de entrega, contactos nem palavras-passe. A Chosunbiz acrescenta que os endereços de e-mail também não foram afetados, enquanto a Aju Press menciona contactos sem nomear explicitamente o e-mail.

O elemento que mais atenção merece são os tokens de ligação. Consoante o tipo e as permissões, esses tokens podem permitir entrar noutro serviço sem palavra-passe. Não encontrei nada nas duas fontes sobre que tipo de tokens eram nem a que serviços se ligam, e a empresa diz que os revogou. Nada indica que alguém os tenha usado antes da revogação.

### Atlas Kitchen: nomes, e-mails e detalhes de encomendas

Segundo a CNA, a Atlas Kitchen, uma plataforma que afirma no seu site que centenas de marcas de restauração a utilizam, comunicou a 9 de dezembro a clientes de pelo menos quatro estabelecimentos de Singapura (Khao, Jett Barbecue, Epikebabs e Dame Museum Cafe) que um terceiro não autorizado acedeu aos seus dados e/ou os copiou durante um ataque aos seus sistemas entre 27 e 28 de novembro. Diz que soube pouco antes da meia-noite de 2 de dezembro que informações de clientes podiam ter sido levadas, fechou a via de acesso e reforçou a segurança. A dimensão completa do ataque, incluindo quantos estabelecimentos e clientes foram afetados, continua pouco clara, e a CNA contactou a empresa.

Os dados incluíam nomes de clientes, endereços de e-mail, se encomendaram como convidados, e detalhes da encomenda como datas, horas, conteúdos, montantes, notas e descontos, além de gorjetas, reembolsos e designações do método de pagamento como a marca do cartão. A empresa disse que as notas das encomendas, como requisitos alimentares, também podem ter sido levadas. A sua mensagem aos clientes da Khao diz que dados sensíveis como moradas, números de cartão, dados de conta bancária e palavras-passe não foram afetados, e que as encomendas futuras também não. A Jett Barbecue disse numa mensagem de WhatsApp que foram acedidos nomes, números de telefone, e-mails e detalhes de encomendas, e que apresentou queixa à polícia e notificou a Comissão de Proteção de Dados Pessoais. As duas mensagens divergem quanto aos telefones: a da Atlas, tal como a CNA a reproduz, não os menciona, a da Jett menciona.

### Fraudes com dados verdadeiros

A Jett Barbecue diz ter recebido relatos de mensagens fraudulentas de WhatsApp que pediam aos clientes um depósito de 200 euros e ameaçavam cancelar as encomendas em caso de recusa, enviadas de um número com origem na Índia. Disse que as mensagens usavam dados obtidos a 27 de novembro, avisou que podiam seguir-se outras e que alguns clientes receberam também e-mails de registo e mensagens adicionais de WhatsApp. A Atlas Kitchen diz ter recebido relatos de burlões que se faziam passar por estabelecimentos com detalhes reais de encomendas. Aconselhou os clientes a verificar qualquer pedido de pagamento diretamente com o estabelecimento usando contactos do seu site oficial ou da confirmação original da encomenda, e a não clicar em ligações, não pagar nem usar números de telefone fornecidos numa mensagem suspeita. Quem já pagou ou partilhou dados de cartão deve contactar imediatamente o banco e apresentar queixa à polícia.

A CNA nota que o incidente surge no meio de uma série de violações em Singapura nas últimas semanas, incluindo a que a Autoridade Monetária de Singapura descreveu a 3 de dezembro sobre acesso não autorizado a informações de clientes através da UOB Kay Hian e da Azalea Investment Management, e cerca de 140 mil registos de titulares de autorizações de trabalho comprometidos na Fullerton Health em novembro.

### A minha opinião

Esta é a minha opinião pessoal. Em ambos os casos importa mais o que não foi roubado do que o que foi: nem cartões nem palavras-passe, e ainda assim a fraude já começou em Singapura. Quem sabe o seu nome, o que encomendou e quanto pagou pode contactá-lo fazendo-se passar pelo restaurante. No caso da SOOP, o que me interessa são os tokens, e aguardo algo que mostre que não foram usados. O meu conselho geral a quem recebe uma mensagem sobre uma encomenda: não pague através de uma ligação numa mensagem, pergunte ao restaurante num número que conhece, e não assuma que a ausência de cartões na fuga o protege de fraude.

Tradução automática do original árabe; não revista por um editor humano. A edição árabe é a versão de referência.
