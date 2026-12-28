---
title: "Plugin de backup da Acronis para cPanel e Plesk é atingido por nova falha zero-day já explorada"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "plugin-de-backup-da-acronis-para-cpanel"
summary: "A Acronis lançou correções de emergência para uma falha de alta gravidade em seu plugin de backup para os painéis de hospedagem cPanel e WHM e diz que invasores a exploraram antes de existir uma correção. A agência americana de segurança cibernética CISA adicionou a falha ao seu catálogo de vulnerabilidades conhecidas como exploradas (KEV)."
cover: "/assets/covers/plugin-de-backup-da-acronis-para-cpanel.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

### A falha

Rastreada como CVE-2026-87887, com nota CVSS 7,5, é um problema de autorização incorreta que permite a um invasor remoto sem privilégios acessar informações sensíveis. Segundo o SecurityWeek, não exige interação do usuário, a complexidade do ataque é baixa e não afeta a integridade nem a disponibilidade. A Acronis não publicou detalhes técnicos. Diz que a exploração foi observada em «ataques limitados e direcionados» contra o plugin do cPanel e do WHM.

### Quem é afetado e como corrigir

O plugin do cPanel e do WHM é afetado antes da versão 1.9.3.1031, assim como a versão 1.9.4 até o build 1.9.4.1022. A extensão do Plesk é afetada antes do build 1.8.12.659. Existem correções para a 1.9.3 e para o Plesk. Usuários da 1.9.4 são orientados a voltar para a 1.9.3 e aplicar a correção até a publicação de um build corrigido. Usuários do Plesk que não veem a atualização no catálogo de extensões devem instalá-la manualmente.

### Sinais de comprometimento

A Acronis recomenda verificar mudanças inesperadas nos planos de proteção e comandos desconhecidos antes ou depois do backup nas opções de backup. A CISA fixou um prazo até 17 de dezembro para as agências federais americanas e instou todos os demais a corrigir também.

É o segundo zero-day que a Acronis corrige no mesmo plugin em cerca de três meses. Em setembro, corrigiu a CVE-2026-87886, uma falha de permissões de arquivo inseguras que levava à elevação local de privilégios.

Minha opinião: plugins de backup em servidores de hospedagem tocam bancos de dados, caixas de e-mail e contas de sites, então uma falha ali merece ação rápida mesmo com nota de apenas 7,5. Se você opera um servidor com esse plugin, verifique a versão hoje e procure mudanças nos planos de proteção antes de supor que a atualização basta.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
