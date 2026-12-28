---
title: "Duas falhas críticas do Veeam Service Provider Console agora são exploradas, quatro meses após a correção"
date: "2026-12-06"
category: "Vulnerabilidades"
slug: "duas-falhas-criticas-do-veeam-service"
summary: "O Centro Canadense de Segurança Cibernética alertou que invasores começaram a explorar ativamente duas falhas críticas no Veeam Service Provider Console, plataforma que provedores de serviços gerenciados (MSPs) usam para gerenciar o backup e a recuperação de desastres de muitos clientes a partir de um único servidor."
cover: "/assets/covers/duas-falhas-criticas-do-veeam-service.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

O Centro Canadense de Segurança Cibernética alertou que invasores começaram a explorar ativamente duas falhas críticas no Veeam Service Provider Console, plataforma que provedores de serviços gerenciados (MSPs) usam para gerenciar o backup e a recuperação de desastres de muitos clientes a partir de um único servidor. A Veeam é especializada em software de backup e proteção de dados, e suas plataformas são alvo preferido de quadrilhas de ransomware, porque controlar um único servidor pode significar acesso aos backups de todos os clientes de um provedor de uma só vez. A Veeam corrigiu as duas falhas em agosto, mas a exploração ativa começou cerca de quatro meses depois da correção.

### As falhas

A primeira, CVE-2026-58073, recebe 9,5 de 10 na escala CVSS v4, o que a coloca na faixa crítica. Permite que um invasor remoto sem autenticação se passe por um agente conectado e obtenha suas credenciais. A segunda, CVE-2026-58072, recebe 9,0 e é uma falha de path traversal: permite que um invasor grave arquivos em locais do servidor que nunca deveria alcançar, o que pode levar à execução remota de código. Segundo a Field Effect, encadear as duas dá execução de código no servidor que gerencia os backups de cada locatário conectado.

### Quem é afetado e como o ataque funciona

A versão 9.2.1.33875 e todas as anteriores da ramificação 9 são afetadas. A única correção é atualizar para a 9.3.0.35057 ou posterior, lançada em 4 de agosto de 2026. O invasor só precisa de acesso de rede à porta TCP 9999 e de um agente conectado com seu identificador, sem nenhuma interação do usuário, o que faz de qualquer servidor exposto um alvo fácil.

### Por que só a correção pode não bastar

A Field Effect diz que certificados que um invasor obteve antes da correção podem continuar confiáveis após a atualização e que não existe forma documentada de renová-los automaticamente. Aconselha supor que um servidor pode ter sido comprometido se continuou vulnerável depois de 4 de agosto, limitar o acesso à porta 9999, à interface web (1280) e ao gateway (6180) e examinar os logs do servidor em busca de atividade incomum desde agosto.

### Um precedente preocupante

O próprio aviso da Veeam não marcava as falhas como exploradas quando o BleepingComputer publicou, mas o centro canadense relatou a exploração em 2 de dezembro. O BleepingComputer lembra que quadrilhas de ransomware como Akira e Fog já exploraram outra falha da Veeam no Backup & Replication (CVE-2024-40711), porque atingir os backups facilita o roubo de dados e impede que a vítima se recupere sem pagar.

Minha opinião: só a correção pode não bastar aqui. Se você opera essa plataforma, verifique a versão hoje, depois suponha que os certificados de cliente podem ter sido roubados e examine os logs do servidor desde agosto. Bloqueie a porta 9999 em qualquer rede que não precise dela. A diferença entre uma empresa que supera um incidente assim e outra que paga o resgate costuma estar na qualidade e no isolamento de seus backups, e em nada mais.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
