---
title: "Group-IB expõe as ferramentas do Patchwork e o malware BADNEWS usados contra alvos governamentais e de telecomunicações no Paquistão"
date: "2026-12-07"
category: "Vulnerabilidades"
slug: "group-ib-expoe-as-ferramentas-do"
summary: "Pesquisadores da Group-IB encontraram dois diretórios abertos administrados pelo Patchwork, um grupo de ameaça ligado à Índia. Os arquivos mostram como o grupo realiza ataques contra redes governamentais, de telecomunicações e de provedores de internet no Paquistão e em países vizinhos."
cover: "/assets/covers/group-ib-expoe-as-ferramentas-do.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

Pesquisadores da Group-IB encontraram dois diretórios abertos administrados pelo Patchwork, um grupo de ameaça ligado à Índia. Os arquivos mostram como o grupo realiza ataques contra redes governamentais, de telecomunicações e de provedores de internet no Paquistão e em países vizinhos. A Group-IB atribui a atividade ao Patchwork com alta confiança e diz ter usado apenas dados públicos e não ter contornado nenhum controle de acesso.

### O que havia nos diretórios

O primeiro continha centenas de scripts de reconhecimento, ataque a credenciais e exploração, além de logs, capturas de pacotes e pacotes Android. O segundo continha duas listas de senhas voltadas a uma única organização paquistanesa. Mais de quatro em cada cinco senhas eram variações do nome da organização, o que aponta para palpites previsíveis e não para credenciais vazadas.

Os operadores construíram um serviço IMAP falso para capturar credenciais do Roundcube e um script para forjar cookies de sessão do Roundcube. Também miraram Zimbra, Control Web Panel, GeoServer, plugins do WordPress e Cisco Smart Install. A Group-IB não encontrou provas de que as tentativas de falsificação tenham produzido uma sessão autenticada, mas confirmou que os operadores obtiveram dados de configuração de um aparelho de rede e dados de aplicativos de serviços expostos.

### Cadeia de infecção

Os e-mails de phishing vêm de caixas de correio comprometidas e trazem um arquivo RAR protegido por senha com um arquivo LNK malicioso. O arquivo executa um comando PowerShell ofuscado que mostra um PDF de isca, muitas vezes um documento real roubado de uma caixa de correio comprometida, baixa um executável legítimo assinado e uma DLL maliciosa e cria uma tarefa agendada que roda a cada minuto com nomes que imitam as atualizações do Google e da Microsoft.

A DLL descriptografa o BADNEWS e o executa apenas na memória. O BADNEWS coleta o nome do computador, o GUID da máquina, detalhes do firmware, o IP público e o país, depois envia sinais por HTTPS POST. Pode executar comandos, listar diretórios, enviar e baixar arquivos, tirar capturas de tela e registrar teclas digitadas. Os servidores C2 devolveram respostas vazias durante a análise, o que sugere que os operadores escolhem as vítimas de interesse no lado do servidor.

### Recomendações

A Group-IB aconselha bloquear os domínios e endereços IP publicados, monitorar tarefas agendadas que rodam a cada minuto a partir de C:\Users\Public ou C:\Windows\Tasks, inspecionar arquivos protegidos por senha que contenham arquivos LNK, corrigir servidores de e-mail e aparelhos de rede expostos e exigir autenticação multifator contra o password spraying. Uma referência nos arquivos mostra interesse em uma organização e não prova comprometimento.

Minha opinião: o perigoso é que a isca se apoia em caixas de correio comprometidas e em documentos reais roubados, então a mensagem parece legítima. A autenticação multifator e servidores de e-mail corrigidos fecham grande parte dessa porta.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
