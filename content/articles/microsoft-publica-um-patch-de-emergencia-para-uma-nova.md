---
title: "Microsoft publica um patch de emergência para uma nova falha no IIS explorada na prática, dois dias depois da atualização mensal"
date: "2026-12-14"
category: "Vulnerabilidades"
slug: "microsoft-publica-um-patch-de-emergencia-para-uma-nova"
summary: "A Microsoft lançou atualizações de segurança de emergência fora do ciclo mensal para corrigir uma nova falha crítica no Internet Information Services (IIS), o software de servidor web que Windows e Windows Server usam para hospedar sites, aplicações e serviços. A falha é registrada como CVE-2026-105519; a empresa diz estar \"ciente de exploração ativa\" e a classifica como crítica."
cover: "/assets/covers/microsoft-publica-um-patch-de-emergencia-para-uma-nova.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

Dependendo da configuração, um atacante poderia contornar restrições de acesso, alcançar informações sensíveis e funcionalidades protegidas, causar condições de negação de serviço ou executar código remotamente. Essa lista é a diferença entre uma falha que revela informações e uma que abre um servidor inteiro. O Centro de Resposta de Segurança da Microsoft disse em publicação no X que a empresa "classifica esta vulnerabilidade como crítica e estamos cientes de exploração ativa", e recomendou com firmeza instalar a atualização rapidamente, começando pelos servidores IIS expostos à internet e pelos sistemas que hospedam aplicações sensíveis ou críticas para o negócio.

A parte mais importante deste incidente é de onde ele vem. Um porta-voz da Microsoft disse que a falha foi identificada "durante nossa investigação do CVE-2026-142748", a vulnerabilidade conhecida como NemesIIS, corrigida em 8 de dezembro na atualização mensal. O porta-voz acrescentou: "Identificamos uma vulnerabilidade separada que afeta o Internet Information Services (IIS). Aceleramos o desenvolvimento e a publicação de uma atualização de segurança fora de ciclo para tratar desse problema e ajudar a proteger os clientes." As duas falhas não são a mesma, mas ficam no mesmo lugar: a camada ASP.NET acima do IIS que cuida da autenticação de usuários e das restrições de acesso.

A Microsoft não revelou quando detectou a exploração pela primeira vez, quem está por trás nem onde a falha foi divulgada publicamente antes. A orientação inicial da atualização de emergência também listava detecções do antivírus Microsoft Defender ligadas ao NemesIIS, o que levanta perguntas sobre o quanto as duas falhas se relacionam, perguntas ainda não resolvidas publicamente.

Há um contexto institucional que ajuda administradores de sistemas. A agência americana de segurança cibernética e de infraestruturas incluiu a falha anterior, CVE-2026-142748, em seu catálogo de vulnerabilidades exploradas conhecidas em 9 de dezembro, e emitiu orientação urgente para aplicar as atualizações do .NET Framework de 8 de dezembro e reiniciar os sistemas afetados, priorizando servidores IIS expostos à internet. Para quem não pode corrigir de imediato, recomendou restringir o acesso a esses servidores com regras de firewall de aplicação web, com o aviso explícito de que tais regras são controle compensatório temporário e não substituem o patch. A parte mais importante dessa orientação vem depois da instalação: trocar as chaves de máquina do ASP.NET e então reiniciar o IIS ou o host, porque a falha afeta o pipeline de compilação subjacente do ASP.NET, ou seja, atinge qualquer aplicação ou framework de terceiros que dependa dele.

Na prática a prioridade é clara: quem opera um servidor IIS com aplicação que usa autenticação por formulários e regras de acesso baseadas em configuração deve instalar a atualização de emergência antes do fim da semana, e deve supor que o servidor foi explorado se estava exposto à internet e sem correção. Essa suposição não é pessimismo, é precaução barata: trocar chaves, revisar contas criadas recentemente e verificar arquivos alterados nos caminhos da aplicação.

O que merece atenção é a própria sequência: um patch mensal em 8 de dezembro, depois uma segunda falha encontrada na investigação da primeira, depois uma atualização de emergência em 10 de dezembro. Essa sequência explica por que corrigir periodicamente não basta, e por que qualquer equipe técnica precisa de um plano de resposta rápida e não apenas de um calendário de patches. Um adversário não espera a segunda terça-feira do mês.

Para quem não tem equipe técnica, o caminho mais curto é perguntar ao provedor de hospedagem três coisas: meu servidor roda IIS, a atualização de 10 de dezembro foi instalada, e a aplicação usa autenticação por formulários e regras de acesso baseadas em configuração?

Num sentido mais amplo, o maior dano nesses casos vem da correção tardia em organizações pequenas e médias, que supõem que seus servidores valem menos. Uma falha não distingue entre o site de uma grande empresa e o de uma clínica, e a diferença real é que a primeira tem uma equipe lendo os avisos enquanto a segunda descobre quando seu site para de funcionar.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
