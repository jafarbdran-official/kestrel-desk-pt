---
title: "Vinte e duas falhas numa noite: o catálogo é uma ordem de trabalho, não uma notícia"
date: "2026-12-18"
category: "Vulnerabilidades"
slug: "vinte-e-duas-falhas-numa-noite-o-catalogo-e-uma-ordem"
summary: "Na noite de 16 para 17 de dezembro, a agência norte-americana CISA acrescentou vinte e duas vulnerabilidades ao seu catálogo de vulnerabilidades exploradas conhecidas, num lote que o site alemão heise descreveu como «invulgarmente grande»."
cover: "/assets/covers/vinte-e-duas-falhas-numa-noite-o-catalogo-e-uma-ordem.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

Na noite de 16 para 17 de dezembro, a agência norte-americana CISA acrescentou vinte e duas vulnerabilidades ao seu catálogo de vulnerabilidades exploradas conhecidas, num lote que o site alemão heise descreveu como «invulgarmente grande». O catálogo não é uma lista de falhas graves mas de falhas cuja exploração real está provada, por isso cada adição significa que a pergunta já não é «isto poderia ser explorado?» mas «foi explorado aqui?».

O que importa a um responsável neste lote não é o número mas a variedade. Inclui uma falha de firewall Cisco com nota 10 no seu serviço VPN, uma travessia de diretórios na interface de gestão FortiWeb com 9,8 que permite contornar a autenticação e executar comandos como administrador, duas falhas Veeam na Service Provider Console, uma com 9,5 que permite imitar um agente gerido e roubar as suas credenciais, e uma falha F5 BIG-IP que permite a qualquer um com papel Manager injetar código pela API REST, ao lado de falhas mais antigas em Apache HTTP Server, na biblioteca ADOdb, no framework Next.js, Tomcat, Grafana, Argo CD, SAP NetWeaver, FileMaker Server, Zyxel e Chromium.

O grupo que pensa que isto está longe é o que devia ler a lista inteira. Inclui uma falha Apache seguida como CVE-2024-38474 que permite execução de scripts via mod_rewrite, uma falha ADOdb seguida como CVE-2025-46337 com nota 10 que permite injeção SQL, e uma falha Next.js seguida como CVE-2025-29927 que permite contornar a autorização quando é tratada em middleware. Os próprios números levam a mensagem: falhas de 2024 e 2025 são acrescentadas agora, o que significa que alguém ainda não as corrigiu, e a exploração não espera por uma atualização anual.

A primeira lição deste lote é o volume. Vinte e duas falhas numa noite não são um acontecimento que uma equipa resolva com um email, é uma lista que tem de ser ordenada. A ordem não é por nota mas pela pergunta prática: quais destes produtos usamos, quais estão expostos à internet e quais dão controlo total do ativo depois de explorados? A nova diretiva da agência diz que a prioridade vai para ativos expostos publicamente cujo comprometimento dá «controlo total após exploração», e que os de menor risco podem ser adiados.

A segunda lição é a diferença entre corrigir e limpar, que voltou em três falhas do lote. Segundo a heise, a Lava Security publicou uma análise de um ataque que usou a falha FortiWeb para criar contas de administrador do próprio atacante, e essas contas continuam a funcionar depois de uma atualização. Quem corrige sem verificar contas pensa que fechou a porta e deixa uma chave lá dentro. O mesmo vale para a falha Veeam, onde a imitação entrega as credenciais de um agente gerido, e credenciais roubadas não são revogadas por uma correção.

A terceira lição diz respeito às falhas que nunca chegam ao catálogo. A nota de que a Acronis ainda não foi acrescentada significa que existem falhas exploradas conhecidas dos investigadores e ausentes da lista, e que o catálogo é um indicador, não um inventário. A heise noticiou que os utilizadores da versão 1.9.4 do plugin Acronis Backup para cPanel e WHM têm de voltar à linha 1.9.3 porque a empresa ainda prepara uma correção para a versão nova, e que a empresa avisa sobre duas outras falhas corrigidas pela versão 1.9.3.1036. É uma posição estranha que vale dizer com clareza: atualizar para o mais recente nem sempre é o caminho seguro, e às vezes a solução é recuar.

A quarta lição conta mais para as equipas de resposta: a CISA não publica detalhes dos ataques nem indicadores de comprometimento. A heise disse que isso deixa «poucos indicadores» aos administradores. O catálogo diz o que corrigir e não o que procurar. Quem espera indicadores prontos esperará mais; quem quer saber se uma falha foi explorada nos seus sistemas tem de construir a busca a partir da natureza da falha: uma conta que apareceu, um caminho de ficheiro estranho, um pedido invulgar, uma falha no registo.

A decisão de um responsável de segurança cabe em cinco passos práticos. Primeiro, traduzir o lote num inventário: quais dos produtos listados estão mesmo em uso, e em que versão. Segundo, ordenar primeiro os ativos expostos à internet, porque só esses podem ser explorados antes da correção. Terceiro, examinar cada ativo depois de corrigir em busca de sinais de exploração, em vez de supor que está limpo porque a atualização funcionou. Quarto, rodar os segredos que passam por esses ativos, de chaves de serviço a credenciais de agentes. Quinto, manter um registo escrito do que foi corrigido, do que não foi e porquê, porque o próximo incidente começará nesse registo.

A prioridade merece uma pausa. Quem lê 22 falhas numa noite pode concluir que o sistema está a colapsar, ou que o anúncio está inflacionado. A verdade é mais simples: o catálogo reflete o que os investigadores encontraram e publicaram, não o que acontece no mundo inteiro. Pode haver falhas exploradas que ninguém conhece, e uma falha da lista pode não significar nada para uma organização. Uma boa decisão assenta não no número de falhas mas num mapa de ativos.

Uma nota final sobre falhas antigas é a mais importante do lote. A presença de uma falha Apache de 2024, de uma falha Zyxel de 2022 e de duas falhas Apple de 2022 numa lista de exploração ativa em dezembro de 2026 significa que a vida útil de uma falha não é um ano mas muito mais. Os sistemas antigos que continuam a correr porque «funcionam» são os que acrescentam à lista nomes que as pessoas reconhecem de há anos. É o grupo que se julga seguro porque ninguém se interessa por ele, e que na verdade só está seguro enquanto ninguém se interessar.

O que continua desconhecido deve ser dito: quais destas falhas foram realmente exploradas no Médio Oriente ou em organizações árabes, e se os setores público ou financeiro estiveram entre as vítimas. A CISA nada publicou sobre isso, e nenhuma empresa regional comentou. O que está estabelecido é que o catálogo se tornou numa longa ordem de trabalho numa só noite, e que quem o lê como notícia perde o tempo que outro passa a lê-lo como plano.

Mais neste site: a falha Cisco com nota 10, a falha IIS2Bleed e a Proteção Avançada da Google.

Também em árabe: النسخة العربية · e em inglês: English version.
