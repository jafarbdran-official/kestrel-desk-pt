---
title: "A vulnerabilidade «NemesIIS»: servidores Windows comprometidos com um único pedido horas depois da correção"
date: "2026-12-10"
category: "Vulnerabilidades"
slug: "nemesiis-aspnet-iis-critical-flaw"
summary: "Leia este artigo em árabe: versão árabe deste relatório…"
cover: "/assets/covers/nemesiis-aspnet-iis-critical-flaw.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A Agência de Cibersegurança e Segurança de Infraestruturas dos Estados Unidos (CISA) emitiu a 10 de dezembro um alerta urgente a pedir às organizações que corrijam uma vulnerabilidade crítica em servidores Windows que executam sites antigos baseados em ASP.NET, depois de a sua exploração real ter sido observada em ataques que começaram nas mesmas horas em que a Microsoft publicou a sua atualização de segurança, a 8 de dezembro. A falha tem o número CVE-2026-142748, chama-se «NemesIIS» e a sua gravidade é classificada em 9,8 de 10.

A descrição técnica curta é que o atacante não precisa de palavra-passe, nem de conta, nem de interação do utilizador: um único pedido HTTP cuidadosamente construído basta para executar código no servidor com as permissões da aplicação web. Isso significa que qualquer servidor com Windows Server e ASP.NET clássico ativado pode estar exposto, mesmo que aloje apenas uma página predefinida.

### Porque é tão grave

O perigo não vem de uma aplicação concreta mas de uma camada partilhada: a falha está no pipeline de compilação dinâmica dentro do próprio ASP.NET, o componente que transforma páginas web em código executável. Por isso qualquer aplicação que dependa dessa camada fica exposta, incluindo produtos muito difundidos como o Exchange com Outlook na web, o SharePoint, o portal RD Web Access para ambiente de trabalho remoto, os servidores de atualização do Windows (WSUS) e as passagens Citrix.

A Palo Alto Networks estimou, numa análise publicada pela sua unidade Unit 42, que a verificação feita na semana anterior à correção, entre 2 e 8 de dezembro, detetou mais de 1,2 milhões de instâncias de ASP.NET expostas à internet distribuídas por cerca de 869 mil endereços IP, e que mais de 90 por cento delas corriam o serviço IIS da Microsoft. Estes números não significam que todos esses servidores estejam comprometidos, mas significam que a superfície potencial de ataque é enorme.

### Como funciona

A vulnerabilidade é uma cadeia de três falhas lógicas no IIS e no ASP.NET, segundo as análises publicadas pelas empresas de segurança. Começa com um caminho no endereço com mais de 259 caracteres e contendo segmentos com vários pontos, o que empurra a verificação antiga de caminho do framework .NET para uma rotina de reserva que não impede sair da pasta do site para ficheiros de sistema dentro do Windows. Depois, um token de sessão sem cookies combinado com uma sequência de dois pontos cria um desalinhamento de ponteiros dentro de um módulo de filtro do IIS, e o IIS e o ASP.NET passam a interpretar de forma diferente a fronteira entre o caminho e a consulta. Por fim, são introduzidas de forma dissimulada aspas e separadores de linha codificados em Unicode no compilador do ASP.NET, que constrói código VB.NET e o executa dentro do processo de trabalho do IIS com as permissões da conta do conjunto de aplicações.

A ironia prática é que o sucesso do ataque não aparece necessariamente nos registos do servidor: o servidor pode devolver um código de erro 500 ou 404 e, mesmo assim, a execução ter acontecido. Por isso as empresas de análise avisaram contra tomar o código de erro como prova de que o servidor está protegido.

### O que aconteceu depois da correção

A Microsoft publicou a atualização a 8 de dezembro e disse no seu aviso que não tinha observado exploração no momento da publicação, mas que a considerava provável. Horas depois, o serviço GreyNoise detetou tentativas reais de exploração, e a 9 de dezembro a CISA acrescentou a falha ao seu catálogo de vulnerabilidades exploradas conhecidas e fixou para as agências federais civis um prazo de correção a 12 de dezembro.

A empresa Huntress detetou uma escalada rápida da exploração: 532 servidores afetados até às 16:37 de 9 de dezembro, depois 1.579 servidores em cerca de 1.437 organizações até às 21:00, e depois 2.261 anfitriões até às 02:30 de 10 de dezembro. A empresa diz que a maioria dos servidores comprometidos foi apenas sondada, com os atacantes a executar comandos de reconhecimento simples como o nome de utilizador, o nome da máquina e as definições de rede, e que uma minoria registou atividade posterior: webshells, tentativas de roubo de credenciais, mineração de criptomoedas e software malicioso.

O mais grave que os analistas observaram é o roubo da chave de máquina (machineKey) do ASP.NET em alguns casos, já que um pequeno ficheiro é carregado na memória do serviço IIS sem ser escrito no disco e a chave que protege o «ViewState» é extraída. Isso significa que corrigir o servidor apenas pode não ser suficiente, porque quem tem a chave pode voltar ao ambiente através de pedidos que parecem legítimos.

### O que fazer agora

O primeiro passo é instalar as atualizações do .NET Framework publicadas a 8 de dezembro e reiniciar o servidor. A insistência no reinício é deliberada: os componentes afetados permanecem em memória até o sistema reiniciar, e não basta que uma ferramenta de gestão de correções mostre a atualização como «instalada» enquanto o reinício está pendente. A prioridade são os servidores ligados à internet nas portas 443 e 80, e depois os servidores internos para impedir o movimento lateral.

Após a instalação, é preciso rodar as chaves de máquina do ASP.NET e depois reiniciar o IIS ou o servidor para aplicar a alteração, o que a CISA e as empresas de análise descrevem como a melhor medida de remediação para ambientes que possam ter sido afetados. E se a correção imediata não for possível, as regras de firewall de aplicações web (WAF) servem apenas como medida temporária, não como substituto da atualização.

A isso acrescenta-se a procura nos registos de sinais de exploração: caminhos longos com segmentos de vários pontos, tokens de sessão sem cookies, delimitadores Unicode codificados e chamadas inesperadas ao compilador vbc.exe de dentro do processo de trabalho w3wp.exe. Este último sinal é precisamente o que os investigadores procuram no próprio servidor.

E há um detalhe que deve ser conhecido por quem administra sistemas antigos: a empresa de segurança Kudelski noticiou que a Microsoft não incluiu uma atualização para o Windows Server 2012 e 2012 R2, o que significa tratá-los como sistemas afetados sem correção disponível, e passar para um servidor mais recente ou isolar o serviço.

### O contexto mais amplo

Esta falha chega numa semana cheia de avisos de segurança: a Agência de Segurança Nacional dos Estados Unidos pediu a 2 de dezembro que se acelere a passagem para criptografia resistente à computação quântica, depois de a Anthropic e a OpenAI terem revelado conclusões sobre fragilidades em alguns sistemas de cifra usados hoje. Os dois assuntos são tecnicamente diferentes, mas a mensagem é a mesma: a infraestrutura de que a internet depende é corrigida mais devagar do que é explorada.

### A minha opinião

Penso que a verdadeira notícia desta vulnerabilidade não é a nota 9,8, mas o intervalo de tempo: uma atualização a 8, exploração registada no mesmo dia, um prazo federal quatro dias depois. Esse intervalo tornou-se a nova norma, e às organizações já não resta tempo para testar atualizações por etapas como faziam há anos.

E o mais importante, na minha opinião, é que a falha vive num componente que muitas organizações não sabem que têm a funcionar. Uma aplicação antiga construída há dez anos, ou um portal de correio de que já ninguém se lembra quem instalou, basta para ser um ponto de entrada. O que mais me preocupa na nossa região é que muitos destes sistemas são administrados sem um registo claro do que corre neles, e ficam sem correção não por negligência mas porque ninguém sabe que existem.

E aconselho os responsáveis a duas coisas simples antes do fim da semana: inventariar tudo o que corre sobre IIS na sua rede, e atualizar primeiro o que está virado para a internet. Esse inventário serve para esta falha e para todas as que vierem, e custa menos do que qualquer ferramenta de proteção que comprem depois.

Tradução automática do original árabe; não revista por um editor humano. A edição árabe é a versão de referência.
