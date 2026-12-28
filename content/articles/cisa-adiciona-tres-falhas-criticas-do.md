---
title: "CISA adiciona três falhas críticas do PingIDM e do Azure API Management à sua lista de vulnerabilidades exploradas"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "cisa-adiciona-tres-falhas-criticas-do"
summary: "A agência americana de segurança cibernética e de infraestrutura (CISA) adicionou na sexta-feira três falhas que afetam o Ping Identity PingIDM (antes ForgeRock Identity Management) e o Microsoft Azure API Management ao seu catálogo de vulnerabilidades conhecidas como exploradas (KEV), dando às agências federais até 7 de dezembro de 2026 para corrigir, segundo o The Hacker News."
cover: "/assets/covers/cisa-adiciona-tres-falhas-criticas-do.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

### As três falhas

A CVE-2026-80325, com nota 9,3, está no PingIDM e permite que um usuário autenticado execute scripts arbitrários no servidor por meio da validação de objetos de política e assuma o controle do aplicativo. A CVE-2026-80326, também 9,3, permite que um usuário com menos privilégios contorne os controles de acesso em nível de campo por meio da cópia de objetos gerenciados e obtenha privilégios elevados.

A CVE-2026-139934, com nota 9,8, está no Azure API Management. Permite que um invasor remoto sem autenticação envie requisições elaboradas para realizar operações administrativas, incluindo o gerenciamento de segredos. Afeta apenas o nível APIM Classic; os níveis v2 e Consumption não são afetados.

### O que se sabe sobre a exploração

Nem a CISA nem a Ping Identity publicaram indicadores de comprometimento, detalhes sobre vítimas ou atribuição. O pesquisador de segurança Bruno Mendes, da Ethiack, recebe o crédito por descobrir e relatar as falhas. A falha do Azure foi adicionada cerca de uma semana depois que a Autoridade Nacional de Segurança da Noruega (NSM) disse que ela estava sendo usada contra empresas de energia norueguesas. A Microsoft diz ter corrigido o problema no lado da plataforma em 19 de novembro de 2026, e não há atualização para baixar.

Minha opinião: se você opera o PingIDM, verifique a versão e corrija hoje. Se usa o APIM Classic, confirme o estado da correção com a Microsoft e examine os logs das operações administrativas. São sistemas de identidade e gateways de API, e controlá-los significa ter as chaves da rede.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
