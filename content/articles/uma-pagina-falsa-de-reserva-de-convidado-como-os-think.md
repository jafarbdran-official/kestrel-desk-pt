---
title: "Uma página falsa de reserva de convidado: como os think tanks são visados na linguagem dos convites de imprensa"
date: "2026-12-18"
category: "Segurança corporativa"
slug: "uma-pagina-falsa-de-reserva-de-convidado-como-os-think"
summary: "A 17 de dezembro, a empresa de cibersegurança Iru publicou um relatório sobre uma campanha de espionagem que atribui com confiança moderada a um grupo ligado ao governo iraniano, visando investigadores e antigos responsáveis através de sites parecidos com a CBS News e o Atlantic Council, incluindo formulários falsos de reserva de convidado e de inscrição em reuniões."
cover: "/assets/covers/uma-pagina-falsa-de-reserva-de-convidado-como-os-think.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

A 17 de dezembro, a empresa de cibersegurança Iru publicou um relatório sobre uma campanha de espionagem que atribui com confiança moderada a um grupo ligado ao governo iraniano, visando investigadores e antigos responsáveis através de sites parecidos com a CBS News e o Atlantic Council, incluindo formulários falsos de reserva de convidado e de inscrição em reuniões. O relatório, coberto pela CyberScoop e pela DFIR Wire, descreve uma campanha que a empresa chama RandApp e que entregou uma backdoor conhecida como DotNetAgent, com datas de entrega desde julho.

O que merece atenção não é o malware mas o engodo. Um investigador de um think tank, ou um antigo responsável que aparece na televisão, é convidado com regularidade a comentar nos media. Em tempo de guerra, as redações e os centros de política procuram especialistas em Irão, por isso os convites verdadeiros chegam muitas vezes. Entre eles chega um de um site que parece a CBS News e pede ao destinatário que preencha um formulário de reserva de convidado. Nada na sua forma difere dos convites que recebe todas as semanas.

Segundo o relatório, a campanha construiu páginas parecidas com a CBS News e o Atlantic Council, e depois usou a primeira para alojar um formulário falso de convite de convidado. O investigador da Iru Cristian Molina escreveu que a empresa avalia «com alta confiança que a campanha foi construída para chegar a fellows de think tanks, antigos responsáveis e especialistas externos a quem os media pedem comentário», e que ambos os engodos se centraram em convites de convidados. A CBS News, o Atlantic Council e a RAND Corporation confirmaram não ter qualquer ligação à campanha, segundo a empresa.

O nome RandApp vem de um ficheiro que os sites falsos servem aos Mac. Não é uma escolha ao acaso: investigadores e fellows de política usam Mac intensamente, e o software de vigilância em macOS é menos comum do que em Windows, pelo que a expectativa de risco do alvo é menor.

### A cronologia: a infraestrutura segue o calendário da guerra

A parte mais importante do relatório são as datas. O registo dos domínios da campanha começou a 17 de fevereiro, pouco antes do início dos ataques norte-americanos e israelitas contra o Irão, e continuou até ao fim de julho. Houve mais atividade a 20 de maio, quando um bloqueio naval norte-americano aos portos iranianos e um cessar-fogo estavam ambos em vigor. A VirusTotal viu pela primeira vez uma compilação RandApp a 5 de julho, três dias antes de o cessar-fogo colapsar. Molina escreveu que «a infraestrutura da campanha segue o calendário da guerra».

Essa frase é a análise. Uma campanha criminosa comum escolhe alvos por dinheiro; uma campanha de espionagem ligada a um serviço de informações escolhe-os pela necessidade desse serviço num momento político concreto. Registar domínios antes dos ataques implica preparação, e construir em julho implica que alguém queria acesso a especialistas no momento em que a sua opinião se tornava valiosa. O padrão não prova quem está por trás, mas explica porque isto merece mais seriedade do que um incidente de phishing comum.

### Porque «cole este comando» é pior do que «clique nesta ligação»

A técnica usada aqui é conhecida como ClickFix, ou «colar para corrigir». A página de reserva de convidado não pede palavra-passe. Pede algo que parece técnico e necessário: abrir o Terminal, ou a caixa Executar do Windows, e colar o seguinte comando para confirmar a reserva ou ativar a reunião. Depois, o comando descarrega a backdoor e executa-a com os privilégios do próprio utilizador.

Este método contorna boa parte da proteção construída à volta das ligações: nenhum ficheiro é descarregado com um clique, não aparece aviso do navegador, nenhum anexo é analisado. O comando parece ao utilizador um passo técnico legítimo, e é por isso que funciona. O conselho da Iru é explícito: as equipas de segurança de think tanks, organizações de política e órgãos de comunicação que trabalham a política iraniana devem tratar como maliciosa qualquer página de reunião ou de reserva de convidado que peça para colar um comando no Terminal ou em Executar.

A campanha, tal como descrita, visa um ambiente anglófono, mas o modelo copia-se diretamente para o árabe. Centros de investigação em Beirute, Amã, Doha e no Cairo, jornalistas que cobrem o Irão e a região, e antigos responsáveis que aparecem na televisão recebem convites para entrevistas e formulários de inscrição. O que os separa do alvo norte-americano é a língua, não a lógica.

Nesta região há uma camada extra: muitas destas instituições trabalham com orçamentos pequenos, sem equipa de segurança dedicada, com dispositivos partilhados e investigadores que usam contas pessoais para o trabalho. Isso torna o engodo mais eficaz, porque quem recebe o convite é também quem decide se a ligação é segura.

Quatro medidas servem a um pequeno centro de investigação como a uma grande instituição. Primeiro, uma regra escrita de que qualquer convite de convidado ou de reunião se verifica por um canal conhecido de antemão, não pela própria ligação: o telefone do coordenador, o site oficial da organização, um endereço de correio conhecido. Segundo, proibir colar comandos como política, e formar os investigadores de que qualquer página que peça um comando no terminal é um ataque. Terceiro, separar os dispositivos de trabalho sensível da navegação diária, e correr proteção em Mac tal como em Windows. Quarto, vigiar domínios suspeitos com nomes de órgãos de comunicação e think tanks, porque registá-los semanas antes é o que torna o engodo possível.

Aqui não se comprometeu nenhum servidor nem houve roubo massivo de palavras-passe; a profissão da vítima foi usada como arma. Quem está habituado a ser convidado a comentar não achará estranho mais um convite. A defesa neste tipo de ataque não vem de uma firewall mas de um hábito: verificar por um canal conhecido antes de qualquer clique ou colagem. Quem pensa que o perigo começa ao ver um ficheiro estranho deve saber que hoje começa ao ver um convite que parece normal.

Mais neste site: a Proteção Avançada da Google, as câmaras Apple Home e o Galaxy S26 Defence.

Também em árabe: النسخة العربية · e em inglês: English version.
