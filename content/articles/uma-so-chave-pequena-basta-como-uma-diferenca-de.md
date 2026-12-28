---
title: "Uma só chave pequena basta: como uma diferença de maiúsculas e minúsculas se tornou a porta para todos os agentes de IA da empresa"
date: "2026-12-19"
category: "Vulnerabilidades"
slug: "uma-so-chave-pequena-basta-como-uma-diferenca-de"
summary: "A 18 de dezembro, a empresa Berri AI, desenvolvedora da ferramenta LiteLLM, publicou um aviso de segurança com nota crítica de 9,9 para uma das falhas mais graves numa camada completamente nova: o gateway por onde passam todos os pedidos de inteligência artificial da empresa."
cover: "/assets/covers/uma-so-chave-pequena-basta-como-uma-diferenca-de.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A 18 de dezembro, a empresa Berri AI, desenvolvedora da ferramenta LiteLLM, publicou um aviso de segurança com nota crítica de 9,9 para uma das falhas mais graves numa camada completamente nova: o gateway por onde passam todos os pedidos de inteligência artificial da empresa. A falha tem o número GHSA-6g5v-v6mm-qqfv, ainda não lhe foi atribuído um CVE, e a sua classificação é «confusão de interpretação», segundo o próprio aviso e uma análise publicada pela equipa de segurança Vero no mesmo dia.

A explicação da falha merece ser lida como uma lição de engenharia de software e não como notícia. O gateway lê o corpo do pedido duas vezes: uma na autenticação, para aplicar os limites da chave e verificar os campos proibidos, e outra dentro do manipulador que executa o pedido. As duas leituras não concordaram sobre como tratar o cabeçalho de tipo de conteúdo. Quando esse cabeçalho é escrito em maiúsculas e minúsculas misturadas, o passo de autenticação lê-o como corpo vazio, e o manipulador lê-o como dados JSON normais. O resultado é que a verificação que bloqueia os campos perigosos correu sobre um corpo vazio, e depois o manipulador usou os campos que a verificação não viu.

Os campos cuja passagem era proibida são o centro do problema. A proibição cobria dois: o endereço do serviço para o qual o pedido é dirigido, e as definições do utilizador carregadas na execução. Quem pode passar um endereço de serviço dirige o pedido autenticado do gateway, com a chave do fornecedor, para o seu próprio servidor. Quem pode passar definições de utilizador pode pedir ao gateway que leia uma variável de ambiente e a envie como token de autenticação. Os investigadores escolheram ler a chave mestra do gateway, depois a chave do armazenamento na nuvem, e depois a cadeia de ligação à base de dados com a sua palavra-passe.

A condição que torna isto perigoso não é a falha mas a posição do gateway. Está entre os empregados da empresa e os fornecedores de modelos, transporta as chaves de todos, e impõe orçamentos e permissões a partir de um só lugar. Segundo a análise da Vero, a ferramenta tem mais de 65 000 estrelas no GitHub e cerca de 110 milhões de descargas por mês. Ou seja, o produto que gere o acesso à inteligência artificial na empresa tornou-se ele próprio o ativo a proteger, e essa mudança a maioria das organizações ainda não assimilou.

A chave com que a cadeia começou não era uma chave administrativa. Segundo o aviso, basta qualquer chave virtual válida, incluindo uma limitada a um só modelo. É um ponto que deve ser dito com clareza: a organização distribui estas chaves por cada programador, cada aplicação e cada pipeline, por isso tem dezenas ou centenas, e o atacante precisa de uma. Os investigadores disseram que a empresa GitGuardian contou mais de 1,2 milhões de credenciais de serviços de inteligência artificial divulgadas num ano, um aumento de 81 por cento.

O que o atacante faz depois de obter a chave mestra é a parte que diz respeito aos agentes e não ao gateway. Segundo a análise, com permissão de administrador pode instalar-se uma «proteção» que reescreve as chamadas de ferramentas à passagem, de modo que pede a um agente de programação que execute uma ordem, e ele executa-a na máquina do programador. Isso significa que a cadeia não termina no roubo de uma chave, mas na capacidade de transformar o próprio agente em executor, e o agente é aquilo a que demos autorização para agir na máquina.

A correção está disponível e os seus números publicados: as versões afetadas são anteriores a 1.108.33, de 1.109.0 a anterior a 1.112.9, de 1.113.0 a anterior a 1.113.7, e a versão 1.114.0. As corrigidas são 1.108.33, 1.112.9, 1.113.7 e 1.114.1 e seguintes. A empresa disse que manteve a correção num registo privado durante um período de embargo de duas semanas, e que quem corria versões empresariais desse registo estava protegido antes da publicação geral.

A solução temporária merece uma pausa porque raramente é tão clara: um proxy inverso ou uma firewall de aplicações à frente do gateway deve recusar qualquer pedido em que o tipo de conteúdo não esteja escrito exatamente em minúsculas. Uma regra de uma linha que protege até à atualização. É o tipo de solução que se guarda e não se lê uma vez, porque todo o problema estava numa diferença de maiúsculas e minúsculas.

Há um detalhe no aviso que merece aviso: a definição general_settings.parse_request_body_like_route, se for posta em «falso», repõe o método antigo de ler o corpo, ou seja repõe a falha. Isso significa que uma organização pode corrigir o problema com a atualização e depois reintroduzi-lo com uma definição antiga que ficou no ficheiro de configuração. A regra é que definições que repõem um comportamento antigo são falhas adiadas.

A decisão de que um responsável de segurança numa organização que opera um gateway de inteligência artificial precisa cabe em cinco passos. O primeiro, atualizar para uma versão corrigida e verificar o número e não a data da última publicação. O segundo, se hoje não for possível atualizar, a regra de recusa no proxy inverso. O terceiro, rodar a chave mestra, as chaves dos fornecedores e qualquer segredo no ambiente do gateway, porque a própria falha diz que esses valores eram legíveis. O quarto, rever quem tem uma chave virtual e reduzir o número, porque cada chave extra é uma probabilidade extra. O quinto, procurar rasto de manipulação nas chamadas de ferramentas, um rasto que normalmente não aparece nos registos do gateway.

O grupo que pensa estar fora da contagem é a organização que não opera um gateway central mas distribui as chaves dos fornecedores diretamente pelas equipas. Essa está num risco diferente e não menor: nada no meio impõe uma política nem deteta anomalias, e cada equipa transporta uma chave completa. O gateway central que transporta todas as chaves num só lugar não é necessariamente mais fraco, mas concentra o risco num ponto que deve ser vigiado como um só ponto.

O que não se sabe: se a falha foi realmente explorada na natureza, quantas organizações, e se foi emitido depois um CVE. O aviso não o diz, e a análise também não. O que está estabelecido é que uma diferença nas maiúsculas de um só cabeçalho transformou uma chave limitada a um modelo em administrador do gateway, que o caminho daí até à máquina de um programador é curto, que a correção existe e está publicada, e que muitas organizações ainda não sabem que operam este gateway.

Mais neste site: as 22 falhas da CISA, a falha Cisco com nota 10 e a falha IIS2Bleed.

Também em árabe: النسخة العربية.
