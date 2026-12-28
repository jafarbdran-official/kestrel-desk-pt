---
title: "Phishing de código de dispositivo: 468 dispositivos fantasmas em 305 organizações do Microsoft 365, e trocar a senha não expulsa o atacante"
date: "2026-12-14"
category: "Segurança corporativa"
slug: "phishing-de-codigo-de-dispositivo-468-dispositivos"
summary: "Atacantes registraram 468 dispositivos fantasmas em ambientes Microsoft 365 de 305 organizações durante uma campanha de phishing em novembro que atingiu 326 identidades de usuário, segundo pesquisadores da Huntress, cujas conclusões a IANS publicou em 10 de dezembro. O importante da campanha não é o tamanho, mas o fato de que trocar a senha não bastou para remover os atacantes."
cover: "/assets/covers/phishing-de-codigo-de-dispositivo-468-dispositivos.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

São esses detalhes pequenos que tornam a detecção possível: um dispositivo com nome estranho aparece na lista de dispositivos, o time de TI nunca o registrou, ele não é usado de um escritório conhecido e começa a acessar arquivos que o dono nunca abriu. Mas detectar exige que alguém esteja olhando e que exista uma lista de referência de dispositivos permitidos.

Wolfgang Goerlich, da IANS, explica por que a técnica se espalha: à medida que as organizações adotam fatores resistentes a phishing como o FIDO2, os atacantes migram para caminhos de login legítimos alternativos, e o fluxo de código de dispositivo é um dos mais visíveis. Jeff Brown, também da IANS, acrescenta que o funcionário realmente entra na página autêntica da Microsoft e aprova sem saber uma sessão iniciada por outra pessoa, e que redefinir a senha devolve o funcionário ao trabalho enquanto o dispositivo do atacante continua registrado, de modo que o funcionário acha o incidente encerrado enquanto a equipe de segurança não tem nenhuma evidência dele.

A IANS recomenda três medidas: restringir a autenticação por código de dispositivo onde ela não é necessária, auditar registros suspeitos de dispositivos e incluir a remoção de dispositivos fantasmas nos procedimentos de resposta a incidentes. A terceira é a mais negligenciada na prática, porque a maioria das equipes trata a conta e não o dispositivo.

O que torna inquietante esse tipo de ataque é que ele não precisa de nenhuma vulnerabilidade. Não há falha da Microsoft para corrigir nem servidor mal configurado para ajustar; o fluxo funciona como foi projetado e o usuário fez o que lhe pediram. A única defesa é política: quem pode usar esse fluxo e quem não pode. Uma organização que hoje não sabe se o permite está exposta sem saber. E uma campanha que atingiu 305 organizações em um único mês é um mecanismo automatizado, não uma operação manual voltada a uma empresa.

Na prática, qualquer organização que use Microsoft 365 deveria fazer uma coisa nesta semana: abrir a lista de dispositivos registrados no Entra ID e compará-la com o que conhece. Todo dispositivo cujo titular e propósito você não consegue explicar merece análise. Depois, vale revisar a política de acesso condicional para restringir o fluxo de código de dispositivo aos aplicativos que realmente precisam dele e bloquear o restante.

Para um usuário comum a regra é simples: não digite numa página de login um código que outra pessoa enviou a você, e não aprove uma sessão que você não iniciou. A página da Microsoft pode ser totalmente autêntica, e é exatamente por isso que a campanha funciona. A segurança aqui não vem só do cuidado com links, mas de uma pergunta: quem iniciou este processo?

A lição de fundo é que a verificação em duas etapas já não é garantia suficiente por si só. O atacante agora se beneficia do segundo fator, porque não rouba a senha: pede à vítima que a use em seu nome. Por isso o pensamento sério de segurança vai além da senha: vincular a sessão a um dispositivo conhecido, encurtar a vida dos tokens e observar o que acontece depois do login, não apenas antes.

Tradução automática; não revisada por um editor. A versão em árabe é a de referência.
