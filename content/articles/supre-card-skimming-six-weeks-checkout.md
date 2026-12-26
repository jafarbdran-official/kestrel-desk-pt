---
title: "Supré: uma janela de pagamento falsa sobre a real, e os dados dos cartões saíram por um canal de videochamada"
date: "2026-12-24"
category: "Vazamentos de dados"
slug: "supre-card-skimming-six-weeks-checkout"
summary: "A marca australiana de moda Supré disse que mais de 32 mil clientes podem ter tido os dados dos cartões roubados num ataque de skimming ao seu site, segundo a ABC a 24 de dezembro e o The Hacker News a 26. A empresa disse que o código malicioso esteve presente na página de pagamento de 10 de novembro a 24 de dezembro, que o removeu e que notificou todas as pessoas que considera afetadas. A SBS not"
cover: "/assets/covers/supre-card-skimming-six-weeks-checkout.webp"
tags: ["Supré", "skimming de cartões", "comércio eletrónico", "WebRTC", "código de terceiros", "Austrália"]
---

A marca australiana de moda Supré disse que mais de 32 mil clientes podem ter tido os dados dos cartões roubados num ataque de skimming ao seu site, segundo a ABC a 24 de dezembro e o The Hacker News a 26. A empresa disse que o código malicioso esteve presente na página de pagamento de 10 de novembro a 24 de dezembro, que o removeu e que notificou todas as pessoas que considera afetadas. A SBS noticiou que o número declarado é 32.462 clientes e que a empresa disse que um serviço externo de análise web foi a causa e foi desativado quando detetado.

O método descrito pelos investigadores é mais grave do que o número: o código não rouba os campos reais do cartão, esconde-os e coloca por cima campos falsos que se parecem. A cliente introduz o número numa janela que parece a do pagamento, os dados vão para os atacantes, depois a janela falsa fecha-se e aparece a real, a compra conclui-se normalmente e não surge erro. Jamieson O'Reilly, responsável da empresa de segurança Dvuln, que verificou o ataque para a ABC, disse que o código foi construído especificamente para roubar dados de cartão a quem compra no site da Supré, e que se esconde com suavidade sem levantar suspeitas.

Ao examinar o código no servidor dos atacantes, a empresa encontrou que recolhia o número completo, a validade e o código de segurança, além de nome, email, telefone e morada, e que o ataque visou 30 por cento do tráfego do site. Nada indicava que estivessem afetados os que pagaram com carteira digital como Apple Pay, Google Pay ou PayPal, porque esses pagamentos não passam pelos campos roubados.

A camada técnica que tornou o ataque difícil de detetar é a saída dos dados. Os investigadores atribuíram-no a um ator seguido como KghRtc, também conhecido como QuickFetch, e disseram que usa WebRTC, a mesma tecnologia que transporta voz e vídeo nas videochamadas, para abrir um canal cifrado sobre HTTPS, trazer por ele o script ladrão e devolver os dados dos cartões cifrados pela mesma via. Isso significa que os dados nunca passaram pelos registos normais do site, e quem procurar o roubo nos registos não encontrará nada, porque o roubo aconteceu no navegador e não no servidor.

A condição técnica mais ampla é que o ataque não violou o site da Supré no sentido habitual mas entrou por código de terceiros. Os investigadores disseram que estas campanhas não comprometem os próprios sites mas atingem redes de distribuição de código aberto, widgets de acessibilidade, scripts de publicidade e análise e contentores do Google Tag Manager comprometidos, e que o ator alterou scripts alojados em vários fornecedores, entre eles ferramentas de acessibilidade, análise e reservas. Uma loja pode estar endurecida e limpa no seu próprio código e continuar exposta por uma única linha que um fornecedor acrescenta.

Isso explica porque não bastam as ferramentas clássicas: a firewall protege o servidor, e o código ladrão trabalha no navegador do cliente depois de ser carregado de um domínio que parece legítimo. Mesmo a política de segurança de conteúdo que fixa os domínios permitidos enfraquece se a lista admitir um contentor de publicidade ou análise onde um fornecedor pode acrescentar o que quiser.

Quem está realmente exposto? A titular do cartão que pagou nesse período, cujo risco é diretamente financeiro porque o número e o código juntos permitem usar o cartão. Quem pensa estar exposto e não está? Quem pagou com carteira digital ou transferência bancária, pois nada indicou que fosse afetado. A distinção importa porque metade do pânico vem de confundir o roubado com o que nunca esteve nesses campos.

A decisão que um responsável de uma loja online árabe deve tomar resume-se a quatro pontos. Primeiro, inventariar todo o código de terceiros na página de pagamento, não no site inteiro, com uma pergunta concreta: quem pode mudar este ficheiro sem o sabermos? Segundo, impedir o carregamento de scripts de domínios desconhecidos e fixar as impressões digitais dos ficheiros permitidos, porque código que muda de fora é uma porta que a firewall não fecha. Terceiro, vigiar a página de fora como o navegador a vê, e não de dentro do servidor, porque este tipo de roubo não aparece nos registos do servidor. Quarto, um plano de notificação que diga ao cliente o que fazer agora, vigiar o extrato e pedir um cartão novo, em vez de se limitar a pedir desculpa.

Para o cliente há uma decisão simples: se pagaste numa loja durante um período suspeito, vigia o extrato pelo menos duas semanas e pede um cartão novo se aparecer qualquer débito que não reconheças, porque o cartão roubado costuma ser usado semanas depois, não no mesmo dia.

O que não sabemos: se os cartões foram realmente usados, quantas pessoas exatamente foram roubadas, se a empresa revelará detalhes sobre o fornecedor por onde entrou o código e se os fornecedores onde os scripts estavam alojados mudarão práticas. O que sabemos é que passaram seis semanas até à deteção, e que a deteção veio de investigadores externos e não da loja.

Descrição de capa (estilo 2, sem texto de fonte, apenas o logotipo): o ecrã de um telefone com uma página de pagamento iluminada dentro de um carro à noite e um reflexo de luz no vidro, sem rostos e sem logotipos. Categoria: Violações de dados. Etiquetas: Supré, skimming de cartões, comércio eletrónico, WebRTC, código de terceiros, Austrália.
