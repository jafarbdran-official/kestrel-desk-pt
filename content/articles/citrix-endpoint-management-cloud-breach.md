---
title: "Citrix: uma intrusão na véspera de Natal expôs as chaves da gestão de dispositivos"
date: "2026-12-30T10:57:11+03:00"
category: "أمن الشركات"
slug: "citrix-endpoint-management-cloud-breach"
summary: "A Citrix disse na segunda-feira, 28 de dezembro, que um atacante chegou ao ambiente de produção do serviço na nuvem Citrix Endpoint Management a 24 de dezembro e copiou dados de clientes, incluindo credenciais, chaves de API e certificados. A empresa atribuiu o acesso inicial à e"
cover: "/assets/covers/citrix-endpoint-management-cloud-breach.webp"
tags: ["Citrix", "gestão de dispositivos", "rotação de chaves", "falha Apache Axis", "certificados", "phishing", "infraestrutura"]
---

A Citrix disse na segunda-feira, 28 de dezembro, que um atacante chegou ao ambiente de produção do serviço na nuvem Citrix Endpoint Management a 24 de dezembro e copiou dados de clientes, incluindo credenciais, chaves de API e certificados. A empresa atribuiu o acesso inicial à exploração de uma falha num componente Apache Axis, registada como CVE-2026-90436, que permite execução remota de código sem autenticação em produtos que ainda usam o Axis 1.x, descontinuado.

A falha não é nova nem obscura. Foi divulgada a 6 de novembro, acrescentada ao catálogo de vulnerabilidades exploradas da agência cibernética norte-americana a 18 de novembro, e já tinha sido vista em ataques a servidores Atlassian Confluence Data Center e N-able N-central. O que aconteceu à Citrix não foi um dia zero mas uma falha conhecida com correção disponível, que chegou a um grande serviço na nuvem através de um componente antigo que ficou algures na arquitetura.

O que foi levado exatamente? Segundo o comunicado e um aviso separado: credenciais do serviço, bases de dados de clientes, cópias de segurança e dados de dispositivos inscritos. Em detalhe: nomes de utilizador, e-mails e números de telemóvel, dados de dispositivos incluindo histórico de localização, definições de diretório e gateway, e as credenciais, tokens, certificados e chaves configurados no serviço. A Citrix acrescentou uma frase que merece pausa: "Tratamos cada credencial e chave guardada no serviço para um cliente afetado como exposta, incluindo os valores cifrados."

Essa frase é o centro do problema, porque um serviço de gestão de dispositivos não é uma ferramenta administrativa mas um cofre de chaves. Guarda a conta de ligação ao Active Directory, os certificados dos dispositivos, as palavras-passe de Wi-Fi e VPN enviadas para milhares de equipamentos, e as políticas que decidem o que é permitido num telemóvel ou portátil. Quem tem o que está nesse cofre não precisa de atacar o dispositivo de um funcionário, porque lhe pode enviar uma política, um certificado ou um perfil de rede.

A Citrix disse que revogou o acesso do atacante, reconstruiu o ambiente em servidores novos, rodou os segredos que gere, notificou diretamente os clientes afetados, removeu o componente vulnerável e publicou uma correção para o XenMobile Server, a versão instalada nas instalações. Acrescentou que a exploração da falha foi observada em instâncias de XenMobile Server sem mitigação, e que as instalações próprias não estiveram envolvidas na intrusão da nuvem. Não atribuiu o ataque a um grupo conhecido nem encontrou provas de acesso a outros produtos ou serviços da empresa ou da sua casa-mãe.

A organização que se acha fora de alcance é qualquer empresa que use um serviço na nuvem para gerir os dispositivos do pessoal e o trate como ferramenta técnica e não como ativo sensível. Essa empresa não coloca o serviço sob a mesma vigilância dos seus servidores, não roda chaves com calendário e não sabe quantos dispositivos foram inscritos na semana passada.

A decisão não é "mudar a palavra-passe" mas uma rotação ordenada, e a ordem decide se o trabalho é real ou cosmético. Primeiro, os tokens de acesso e chaves de API configurados no serviço, porque abrem as interfaces de gestão. Segundo, os certificados de cada instância, substituídos e não apenas renovados se as chaves privadas estavam num armazém exposto. Terceiro, as credenciais de Active Directory e Entra ID concedidas ao serviço ou através dele, porque abrem a própria identidade. Quarto, as palavras-passe das políticas de dispositivo, incluindo Wi-Fi e VPN, porque estão em cada equipamento inscrito. Quinto, rever dispositivos e contas inscritos desde 24 de dezembro, à procura de uma inscrição que as suas equipas não fizeram.

Junte o que muitos omitem: avisar os funcionários. Quem tem nome, e-mail, telefone e histórico de localização pode construir uma mensagem de phishing convincente em nome do departamento de TI, a pedir "confirmar o dispositivo" ou "voltar a inscrever" através de um link. Chega uma semana depois do incidente, quando todos pensam que acabou.

A lição mais ampla é que a gestão de dispositivos passou a ser uma camada superior da identidade e não um apêndice. Quem planeia resiliência deve perguntar antes do incidente: conseguimos rodar tudo o que está no nosso serviço de gestão num só dia? Se a resposta é não, o problema não é a Citrix.
