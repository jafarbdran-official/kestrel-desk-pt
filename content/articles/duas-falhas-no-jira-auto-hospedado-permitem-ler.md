---
title: "Duas falhas no Jira auto-hospedado permitem ler arquivos sem login, já há tentativas de exploração e 332 servidores estão expostos"
date: "2026-12-14"
category: "Vulnerabilidades"
slug: "duas-falhas-no-jira-auto-hospedado-permitem-ler"
summary: "Duas falhas na versão do Jira que as organizações instalam nos próprios servidores estão registrando tentativas ativas de exploração e permitem a um atacante não autenticado ler arquivos protegidos dentro da aplicação de gestão de projetos. As falhas são registradas como CVE-2026-21606 e CVE-2026-21607, cada uma com nota 8,7 de 10 pelo CVSS versão 4, segundo SecurityOnline e CyberPlux, citando avisos oficiais."
cover: "/assets/covers/duas-falhas-no-jira-auto-hospedado-permitem-ler.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

As organizações rodam o Jira nos próprios servidores porque querem controlar os dados, e muitas vezes porque a aplicação está ligada a sistemas internos. Os arquivos que se pode ler por esse tipo de falha não são imagens nem documentos passageiros, mas arquivos de configuração dentro do diretório WEB-INF, que costumam guardar segredos administrativos como credenciais de um sistema de login único. A Horizon3 levantou esse ponto na sua análise, e é isso que transforma uma falha de leitura de arquivos numa falha de toda a rede: o arquivo lido entrega uma chave para outro lugar.

A Atlassian publicou correções em 17 de novembro, e as versões corrigidas são 10.3.27 e 11.3.13 ou posteriores. Corrigir não basta, porque muitas equipes técnicas adiam a atualização das ferramentas de gestão de projetos: a aplicação funciona, ninguém reclama, e uma atualização parece um risco operacional num momento cheio.

O custo da demora apareceu rápido. O Centro de Cibersegurança do Canadá atualizou o aviso AV26-1166 em 7 de dezembro para registrar que relatos abertos indicam tentativas de exploração contra as duas falhas. Em 6 de dezembro, a Shadowserver encontrou 332 endereços IP de servidores Jira sem correção ainda expostos à internet, liderados por Estados Unidos, Irã e Alemanha, e também observou tentativas de exploração ao vivo nos seus honeypots.

Vale parar numa pergunta: por que as ferramentas de gestão de projetos estão expostas à internet? Na maioria das organizações, um funcionário não precisa acessar o Jira de qualquer lugar do mundo, mas de um escritório ou por uma rede privada. Abri-lo para todos foi uma decisão tomada uma vez por razões operacionais e nunca revista. A falha atual torna visível o custo dessa decisão.

Os passos práticos são claros: atualizar para 10.3.27 ou 11.3.13 ou posteriores, restringir o acesso ao servidor à rede interna ou a uma rede privada, e supor que os segredos dos arquivos de configuração podem ter sido lidos se o servidor esteve exposto e sem correção. Isso significa trocar credenciais ligadas ao login único, renovar chaves secretas e revisar os registros de acesso em busca de requisições com caminhos incomuns.

A lição de fundo é que as ferramentas de trabalho internas se tornaram alvos por direito próprio. O Jira não é um sistema crítico como um banco, mas sabe no que as equipes trabalham, quem trabalha com quem, e às vezes guarda notas e anexos que nunca deveriam ter sido publicados. Quem lê esse quadro pode planejar o próximo ataque com precisão e escolher a mensagem que o engenheiro responsável pelo servidor vai abrir.

Tradução automática; não revisada por um editor. A versão em árabe é a de referência.
