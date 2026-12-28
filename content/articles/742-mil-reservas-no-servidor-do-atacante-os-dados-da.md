---
title: "742 mil reservas no servidor do atacante: os dados da Frontier saíram por uma porta velha"
date: "2026-12-17"
category: "Vazamentos de dados"
slug: "742-mil-reservas-no-servidor-do-atacante-os-dados-da"
summary: "Em meados de setembro, investigadores da Cybernews observavam um servidor deixado aberto na internet. Ao abrir os seus ficheiros, encontraram nove ficheiros CSV com reservas da Frontier Airlines: mais de 742 mil reservas, a mais antiga de 2018 e a mais recente de setembro de 2026. Os ficheiros não estavam nos sistemas da companhia aérea. Estavam num servidor controlado pelo atacante."
cover: "/assets/covers/742-mil-reservas-no-servidor-do-atacante-os-dados-da.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

Esse detalhe muda a leitura do incidente. Na maioria das fugas, o comunicado da empresa diz o que foi levado e quando. Aqui a prova está do outro lado: código de exploit, scripts de acesso e ficheiros de reservas no mesmo lugar. O servidor foi observado fechado a 25 de setembro. A Frontier foi notificada a 2 de outubro. A companhia não confirmou nem desmentiu o relato dos investigadores.

### O que os ficheiros continham

A lista de campos é pesada: nomes completos, telefones e endereços de e-mail, moradas, referências de reserva, aeroportos de origem e destino, marcas temporais de reserva e alteração, e em alguns registos dados completos de cartão em vez dos últimos quatro dígitos.

Essa combinação é o risco real, não o número do título. Um cartão completo abre a porta à fraude de pagamento. Um itinerário verdadeiro abre uma segunda porta: uma mensagem que parece vir da companhia, cita uma referência de reserva real e pede ao passageiro para confirmar dados antes de um «voo cancelado» ou de uma «remarcação». Os dois tipos de fraude alimentam-se, e é por isso que a companhia avisa os passageiros de uma campanha de phishing desde novembro.

Também convém ser preciso: 742 mil registos de reserva não são 742 mil passageiros. Uma reserva pode levar vários viajantes, e um ficheiro é duplicado cada vez que a reserva é alterada. A Frontier não disse quantos cartões nem quantos passageiros estão envolvidos.

### Como o atacante entrou

O material do exploit no servidor desenha uma cadeia que se lê ao contrário. O atacante usou segredos de um ficheiro web.config que parece ter estado exposto, forjou um cookie de acesso e contornou a autenticação. Isso permitiu enviar um ficheiro malicioso, usado para explorar uma falha conhecida de execução remota de código em versões antigas do sistema de gestão de conteúdos Umbraco, registada como CVE-2019-25137. A versão a que o código se refere chegou ao fim de vida em setembro de 2023.

No fim da cadeia, o atacante instalou uma shell web disfarçada de ponto de API legítimo. É a parte tecnicamente mais instrutiva. A porta não foi aberta por um dia zero. Foi aberta por uma chave velha, uma janela conhecida e um sistema que já ninguém corrigia, na fronteira onde encontrava a internet.

### Porque estava ali o cartão completo

A pergunta técnica a fazer à companhia é porque havia dados completos de cartão dentro de um sistema de reservas. Os grandes comerciantes guardam normalmente tokens de pagamento no processador, de modo que o motor de reservas vê uma referência sem valor se sair. Um cartão completo a chegar aos ficheiros de reservas significa que o caminho de pagamento passou por um sistema que o armazenava, ou que registos antigos ficaram onde não deviam. Qualquer auditoria seguinte deve começar aí e não na contagem.

O mesmo vale para a gestão de ativos. A cadeia de entrada não precisava de uma falha nova. Precisava de um sistema em fim de vida em serviço, de um ficheiro de configuração com segredos que ninguém tinha rodado e de um caminho de envio que ninguém tinha restringido. Cada um desses pontos é barato de corrigir, e cada um sozinho teria quebrado a cadeia.

Para escala: os incidentes com números maiores não foram sempre piores. A British Airways em 2018 tocou cerca de 380 mil cartões, a easyJet em 2020 cerca de nove milhões de clientes, a Cathay Pacific 9,4 milhões de passageiros. A diferença é que a primeira levava dados de pagamento e as outras não levavam cartões nessa escala. A contagem atrai o título; o tipo de dado decide o dano.

A lacuna regulatória piora isto. Os Estados Unidos não têm uma lei federal única de notificação de fugas, apenas leis estaduais com limiares diferentes. Um passageiro pode por isso nunca saber que o seu cartão estava naqueles ficheiros, a menos que chegue primeiro uma mensagem de phishing com a sua referência de reserva.

### Contexto incómodo

A Frontier não teve um ano calmo. Enfrenta litígios agregados por fugas em maio e junho que expuseram dados de pelo menos 11.482 pessoas, incluindo números de segurança social. A 2 de outubro emitiu uma notificação separada sobre a sua base de dados de apoio ao cliente, que incluía números de carta de condução. Em novembro avisou os passageiros de mensagens de phishing com dados reais de reservas.

Nenhuma ligação entre os três foi estabelecida. A sequência diz ainda algo sobre exposição: uma companhia de baixo custo com cerca de 170 aviões e receita acima de 3,7 mil milhões de dólares no ano passado, que guardava dados completos de cartão dentro do sistema de reservas enquanto operava um sistema de conteúdos em fim de vida na sua fronteira.

### O que se pode mesmo concluir

Os investigadores costumam perguntar se a empresa detetou a intrusão por si. Não há resposta clara. Os investigadores notaram que os URL e ficheiros internos citados no material do atacante já não estavam acessíveis quando investigaram, o que não prova nada em nenhuma direção.

O que está estabelecido é que o servidor ficou aberto dez dias após a descoberta. Nessa janela, qualquer pessoa podia copiar os mesmos ficheiros. Qualquer resposta ao incidente tem por isso de assumir que os dados saíram mais de uma vez, e que fechar o servidor acabou com a exposição pública e não com a distribuição.

Para quem voou com a Frontier nos últimos oito anos, os passos habituais já não bastam: vigiar o extrato, substituir um cartão guardado na conta e tratar qualquer mensagem que cite uma referência de reserva correta como aviso e não como prova. O número de referência já não é marca de confiança. É o material da campanha.

A pergunta maior fica com a companhia: quantos cartões, que passageiros e porque ainda não há comunicado.

Mais neste site: a fuga da Pizza Hut Japão, a fuga da CDS Superstores e a fuga da plataforma Yotpo.
