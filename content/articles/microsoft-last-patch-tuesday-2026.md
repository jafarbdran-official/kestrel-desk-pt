---
title: "Microsoft corrige mais de 1.300 falhas no último Patch Tuesday de 2026, com duas vulnerabilidades exploradas e o Exchange sem correção definitiva"
date: "2026-12-10"
category: "Vulnerabilidades"
slug: "microsoft-last-patch-tuesday-2026"
summary: "A Microsoft publicou a 8 de dezembro, terça-feira, atualizações que corrigem mais de 1.300 vulnerabilidades no Windows e no software associado, na última ronda do «Patch Tuesday» de 2026. Os números variam ligeiramente entre fontes: a Krebs on Security refere pelo menos 1.326 falhas, 105 delas classificadas como «críticas», enquanto a CyberScoop e a CSO Online falam de 1.329."
cover: "/assets/covers/microsoft-last-patch-tuesday-2026.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A Microsoft publicou a 8 de dezembro, terça-feira, atualizações que corrigem mais de 1.300 vulnerabilidades no Windows e no software associado, na última ronda do «Patch Tuesday» de 2026. Os números variam ligeiramente entre fontes: a Krebs on Security refere pelo menos 1.326 falhas, 105 delas classificadas como «críticas», enquanto a CyberScoop e a CSO Online falam de 1.329. A Krebs descreve-a como a segunda maior ronda de atualizações da história da empresa.

### Duas vulnerabilidades realmente exploradas

Segundo a CyberScoop, a empresa diz que duas falhas mostram sinais de exploração real: no Azure API Management (CVE-2026-139934, elevação de privilégios) e no Exchange Server (CVE-2026-145693, falsificação de identidade). As notas de lançamento não dizem quem as explorou, contra quem nem como, apenas que a exploração foi observada.

A Krebs descreve a do Azure com 9,8 na escala CVSS e indica que os atacantes a usaram para roubar credenciais de interfaces de programação, o que obriga as organizações afetadas a renovar essas credenciais mesmo depois da atualização. A CyberScoop indica que a correção já está disponível.

A do Exchange é uma falha de cross-site scripting (XSS) no Outlook Web Access. A Krebs cita Adam Barnett, da Rapid7: o atacante envia ao servidor um e-mail com texto malicioso e, se o utilizador o abrir no Outlook na web, o atacante pode ler ou enviar correio como a vítima. A CSO Online diz que é a mais perigosa da ronda, com 9,3, e que a empresa a descobriu no domingo. Segundo a Krebs, ainda não há correção definitiva: a empresa reativou uma mitigação temporária que já usou em julho para uma falha anterior, sem marcar data para a correção permanente.

A Krebs cita Chris Goettl, da Ivanti, sobre os efeitos secundários conhecidos dessa mitigação: a impressão de calendários a partir do Outlook Web Access não funciona, as imagens incorporadas podem não aparecer, os calendários publicados podem devolver um erro HTTP 500 e a verificação de estado «OWACalendar.Proxy» pode aparecer como não saudável. Disse que os administradores foram convidados a remover a mitigação após a atualização de julho, que a mitigação removida não regressa sozinha e que a primeira coisa a fazer é verificar o seu estado em cada servidor. Acrescentou que o Exchange Server 2016 e 2019 nunca receberão correção e que a recomendação da empresa é considerá-los permanentemente expostos. É o que disse Goettl, tal como a Krebs o relata.

### Duas vulnerabilidades divulgadas antes da correção

A ronda corrige também duas falhas conhecidas publicamente antes da atualização e sem exploração conhecida, segundo a CSO Online. A primeira está no Entra Connect (CVE-2026-20961) e permite a quem consiga alterar contas locais do Active Directory sequestrar uma conta na nuvem com privilégios e assumir o controlo do tenant cloud. Jack Bicer, da Action1, explica que a falha está na «correspondência forte» entre a conta local e a da nuvem. A segunda está no leitor de ecrã Narrador (CVE-2026-135312) e permite a quem tenha acesso físico contornar o ecrã de bloqueio. Ambas estão classificadas como «importantes» e não «críticas».

### Uma vulnerabilidade do IIS e um único pedido HTTP

A ronda inclui a correção de CVE-2026-142748, uma vulnerabilidade de execução remota de código no .NET Framework com 9,8. Foi descoberta por Adam Cuez, da equipa Searchlight Cyber, segundo a CyberScoop; afeta o IIS com ASP.NET Framework e permite a um atacante não autenticado executar código com um único pedido HTTP. A Searchlight diz que é uma falha lógica e não de memória, que a confirmou numa instalação nova com configuração predefinida e que afeta o Windows Server de 2012 a 2025. A empresa e a OpenAI, cujos modelos ajudaram na investigação, disseram que retêm os detalhes técnicos por agora e partilharam opções de mitigação com a Cloudflare e a Akamai.

### Porque este número enorme?

A CSO Online nota que a Microsoft corrigiu este ano cerca de 6.500 falhas, mais 474 % do que as 1.130 do ano passado e acima do recorde anterior (1.261 em 2020). A CyberScoop indica um total de 6.861, com um aumento superior a 439 %. A diferença entre os dois números deve-se ao método de contagem de cada meio, e não encontrei nas duas fontes nada que o explique.

Ambos os sites citam Satnam Narang, da Tenable: a inteligência artificial mudou a procura de vulnerabilidades ao permitir aos investigadores encontrá-las mais depressa com modelos de fronteira e abertos, e o que era um recorde anual tornou-se um número mensal. Se o ritmo continuar (cerca de 1.269 falhas por mês), 2027 poderá ver entre 12 mil e 15 mil vulnerabilidades, mas disse que o número que afeta realmente a maioria das organizações é muito menor. Andrew Grotto, investigador da Universidade de Stanford, disse que o número recorde alerta para o risco de depender de poucas empresas.

### A minha opinião

Esta é a minha opinião pessoal. Acho que o número grande engana se for lido sozinho, e é o próprio Narang que o diz. Quem administra uma rede não precisa de ler 1.329 entradas, mas três ou quatro: a do Exchange sem correção definitiva, a renovação das credenciais do Azure e a do IIS cujos detalhes a equipa de investigação retém por agora. E acho notável que a boa e a má notícia venham das mesmas ferramentas: os modelos de IA que encontram falhas mais depressa podem ser usados por defensores e atacantes. E como o Exchange 2016 e 2019 não serão corrigidos, acho que quem os executa deve planear a passagem para uma versão suportada.

Tradução automática do original árabe; não revista por um editor humano. A edição árabe é a versão de referência.
