---
title: "ZeroTier: um zero-day numa plataforma antiga pode ter posto as chaves de rede dos clientes nas mãos de um atacante"
date: "2026-12-31T23:06:57+03:00"
category: "ثغرات وبرمجيات"
slug: "zerotier-controller-keys-breach-recreate-networks"
summary: "A ZeroTier, fornecedora de redes virtuais, informou que detetou acesso não autorizado aos seus sistemas em 21 de dezembro, que as conclusões preliminares situam o acesso entre 18 e 22 de dezembro e que abrangeu a sua rede interna, bases de dados e dados de faturação limitados, e"
cover: "/assets/covers/zerotier-controller-keys-breach-recreate-networks.webp"
tags: ["ZeroTier", "redes virtuais", "chaves de controlador", "zero-day", "acesso não autorizado", "infraestrutura", "dois fatores"]
---

A ZeroTier, fornecedora de redes virtuais, informou que detetou acesso não autorizado aos seus sistemas em 21 de dezembro, que as conclusões preliminares situam o acesso entre 18 e 22 de dezembro e que abrangeu a sua rede interna, bases de dados e dados de faturação limitados, e possivelmente repositórios de código. Na atualização de 26 de dezembro disse que a análise inicial da causa aponta para uma vulnerabilidade zero-day até então desconhecida na base de código do Legacy Central, entretanto corrigida.

A empresa acrescentou que rodou todas as credenciais e chaves de segurança, implementou novos servidores, reforçou a monitorização e trabalha com especialistas forenses externos e as autoridades. O The Hacker News noticiou os detalhes em 31 de dezembro, e a SC Media e a CyberInsider em 28 e 25 de dezembro.

A frase mais importante do comunicado é a que fala das chaves. A empresa disse ter apurado que o atacante «pode ter acedido» às chaves dos controladores alojados na ZeroTier, que não pode confirmar se foram acedidas, que não tem evidência disso e que monitoriza indicadores. A formulação deve ser lida devagar: não é negação nem confirmação, é a admissão de que a chave estava ao alcance.

Porque é esta chave tão importante? Numa rede ZeroTier, o controlador é a autoridade que decide que dispositivo é admitido. Ter a chave do controlador significa poder alterar a configuração da rede de um cliente e acrescentar-lhe um dispositivo não autorizado. O atacante não precisa, portanto, de quebrar a firewall do cliente, apenas de inscrever um dispositivo numa rede em que todos lá dentro já confiam.

Por isso a empresa pediu aos clientes que recriem as redes e migrem todos os dispositivos, reponham a configuração de dois fatores e se inscrevam de novo, e vigiem as contas à procura de dispositivos, administradores ou definições desconhecidas. A razão técnica é que o identificador de uma rede não pode ser alterado: não há forma de renovar a chave de uma rede existente, o único caminho é criar uma nova com as mesmas definições e mover os dispositivos. A empresa subiu os limites de redes para permitir manter a antiga e a nova em paralelo durante a migração.

As distinções que a empresa traçou também importam, porque delimitam o dano. Os servidores raiz alojados não foram afetados por serem geridos em separado. Os controladores auto-alojados não foram afetados porque as chaves nunca estiveram na ZeroTier. O tráfego que atravessa as redes é cifrado de ponta a ponta e não pode ser lido pela empresa. O software e o protocolo ZeroTier One não foram afetados, pelo que não foi um ataque à cadeia de fornecimento do código. O que pode ter saído não é o conteúdo das comunicações mas a pertença à rede.

É essa a diferença que o leitor deve retter: em muitos incidentes o perigo é a leitura de dados, aqui o perigo é a admissão de um novo dispositivo numa rede interna. Um dispositivo admitido não lê necessariamente o que passa na rede, mas pode alcançar os serviços que confiam nela: painéis de administração, servidores de ficheiros, sistemas de câmaras, controladores industriais, porque esses sistemas não perguntam quem é, perguntam de que rede vem.

A condição técnica merece uma pausa: a falha não estava no protocolo nem na cifra, mas na base de código «antiga» de uma plataforma web. A camada que levou o atacante às chaves foi uma página velha que não foi atualizada nem retirada, enquanto toda a atenção estava no produto moderno. O padrão repete-se: sistemas que «já ninguém usa» continuam ligados, saem do inventário e continuam a ser a entrada.

Quem está realmente exposto? Não quem usou a rede uma vez, mas toda a organização que depende de controladores alojados como tecido de conectividade permanente: pequenos escritórios que ligam filiais, prestadores que gerem redes de vários clientes e, possivelmente, ligações entre sistemas de operação ou vigilância. Quem se julga a salvo é quem diz que o seu tráfego é cifrado, o que é verdade, mas esquece que a cifra protege o conteúdo, não a pertença.

A decisão de quem defende começa por classificar o que se tem. Se a rede liga painéis de administração ou equipamentos de operação, o controlador não é um serviço administrativo mas a chave de tudo o que está na rede, e deve ser tratado como tal. Os passos práticos: inventariar redes e dispositivos, criar redes novas e mover os dispositivos em vez de apenas mudar uma palavra-passe, reinscrever o dois fatores e depois examinar os registos de pertença à procura de dispositivos que apareceram entre 18 e 22 de dezembro e hoje já não estão.

Há uma pergunta mais profunda a resolver antes do próximo incidente: deve a chave da sua rede estar com outra pessoa? A empresa diz que os controladores auto-alojados não foram afetados porque as chaves nunca estiveram com ela. Isso faz do alojamento uma decisão de segurança e não de comodidade, e quem liga sistemas sensíveis por uma rede alojada aceita que a raiz de confiança fique fora dos seus muros. Está bem quando a escolha é consciente; o risco está em tomá-la sem saber.

A lição que se repete em cada incidente deste tipo: quando um fornecedor diz que «não pode confirmar» que as suas chaves foram roubadas, a resposta correta não é esperar pela confirmação mas agir sobre a possibilidade. Uma chave que pode estar noutras mãos já não é a sua chave.
