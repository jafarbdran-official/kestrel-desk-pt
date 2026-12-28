---
title: "GL.iNet admite ter usado shells reversos em roteadores de clientes ao responder a uma falha"
date: "2026-12-07"
category: "Vulnerabilidades"
slug: "glinet-admite-ter-usado-shells-reversos"
summary: "A GL.iNet confirmou ter aberto conexões de shell reverso com roteadores de clientes ao responder a uma falha de segurança de novembro, usando um endereço IP que pesquisadores haviam sinalizado antes como suspeito, segundo o BleepingComputer."
cover: "/assets/covers/glinet-admite-ter-usado-shells-reversos.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

### Contexto

Em novembro, hackers exploraram uma falha na plataforma de gerenciamento remoto GoodCloud para infectar roteadores e aparelhos KVM de clientes com malware sob medida. Clientes e pesquisadores encontraram infecções e shells reversos em nível root para 170.39.226.219, que se acreditava pertencer aos invasores.

Pesquisadores da RemoteToHome Consulting relataram atividade suspeita em 152 dos 183 roteadores que examinaram, sendo 24 com shells reversos em nível root, 47 com um backdoor persistente mais antigo e 81 com indícios de execução remota de comandos.

### A admissão da empresa

Em uma atualização de 4 de dezembro, a GL.iNet disse que as conexões com o mesmo endereço entre 20 de novembro às 19h13 UTC e 21 de novembro às 12h57 UTC, incluindo shells reversos, faziam parte de sua própria investigação e correção e que a porta 5088 foi usada para reparar os aparelhos. Reconheceu que essas conexões podem ter disparado alertas de segurança.

A divulgação levanta dúvidas sobre como a empresa alcançou remotamente aparelhos de propriedade de clientes, se os usuários a autorizaram e se ela expôs os aparelhos a um risco adicional.

Minha opinião: mesmo que o objetivo fosse o reparo, um acesso em nível root sem consentimento claro enfraquece a confiança. Os donos desses aparelhos devem verificar seus logs e atualizar o firmware.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
