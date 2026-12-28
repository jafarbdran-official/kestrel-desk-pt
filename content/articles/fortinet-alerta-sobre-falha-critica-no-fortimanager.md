---
title: "Fortinet alerta sobre falha crítica no FortiManager explorada ativamente e CISA fixa prazo de 13 de dezembro"
date: "2026-12-14"
category: "Vulnerabilidades"
slug: "fortinet-alerta-sobre-falha-critica-no-fortimanager"
summary: "A Fortinet avisou clientes de que atacantes estão explorando uma vulnerabilidade crítica de contorno de autenticação no FortiManager e no FortiAnalyzer que permite a um atacante não autenticado executar código ou comandos por meio de requisições HTTP ou HTTPS especialmente criadas. A falha é registrada como CVE-2026-147577 e tem nota de gravidade 9,6 de 10, segundo o BleepingComputer em 10 de dezembro."
cover: "/assets/covers/fortinet-alerta-sobre-falha-critica-no-fortimanager.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A Agência de Cibersegurança e Segurança de Infraestruturas dos Estados Unidos incluiu a falha no catálogo de vulnerabilidades exploradas conhecidas e deu às agências federais até 13 de dezembro para corrigi-la. A falha afeta o FortiManager e o FortiAnalyzer nas versões 7.6.8, 8.0.1 e 8.0.2, e as correções estão disponíveis na 8.0.3 ou posterior e na 7.6.9 ou posterior. A Fortinet disse que não há patch virtual disponível no momento, o que significa que um firewall externo não consegue fechar a falha em nome do equipamento.

Esse detalhe é o mais importante deste incidente. O FortiManager não é um equipamento comum na rede; é a ferramenta pela qual uma organização administra de forma centralizada dezenas de firewalls Fortinet: políticas, atualizações, contas e registros de tráfego. Quem passa pelo login da sua interface administrativa não compromete um único equipamento, mas alcança a chave que abre toda a rede, e pode mudar políticas, criar contas ou desativar proteções sem tocar diretamente em nenhum firewall.

A correção imediata da Fortinet é atualizar para as versões indicadas. Para quem não pode atualizar agora, a empresa recomenda restringir o acesso administrativo a uma lista de endereços IP confiáveis por meio de políticas locais, configurar hosts confiáveis para todas as contas de administrador ou desativar o acesso administrativo por HTTP e HTTPS. Juntas, essas medidas significam uma coisa: manter a interface administrativa invisível a partir da internet, porque, se estiver visível, é um alvo aberto.

Ajuda saber que a falha foi descoberta internamente por Theo Leleu, integrante da equipe de segurança de produtos da Fortinet, segundo a empresa. Grandes fabricantes encontram muitas das próprias falhas, mas nem sempre chegam antes dos atacantes à exploração. A diferença entre uma descoberta interna silenciosa e uma que vem depois da exploração é a diferença entre uma atualização de rotina e uma crise.

O mais perigoso nesse tipo de incidente é que ele não se vê. Os usuários não notam nada, os serviços funcionam, as políticas parecem normais, porque um atacante no controle da ferramenta de gestão pode esconder seus rastros nos próprios registros. Por isso verificar a integridade dos equipamentos administrativos importa mais do que qualquer outra medida, e ao mesmo tempo é mais difícil.

A lição de fundo é que a segurança da rede hoje é a segurança das ferramentas que administram a rede. Uma organização pode comprar o melhor firewall do mercado e deixar o console de gestão que o controla exposto atrás de uma única senha. Isso é menos um erro técnico do que um erro de prioridades: a proteção se mede pelo que protege as ferramentas, não pelo que as ferramentas protegem.

Tradução automática; não revisada por um editor. A versão em árabe é a de referência.
