---
title: "Vazamento do Arara Message no Japão: balanço final chega a 82 milhões de endereços de e-mail de 369 empresas, a partir de uma falha de injeção de SQL"
date: "2026-12-07"
category: "Vazamentos de dados"
slug: "vazamento-do-arara-message-no-japao"
summary: "A japonesa Paycloud Holdings, em divulgação protocolada em 4 de dezembro, anunciou os resultados de uma investigação externa sobre o vazamento do Arara Message, serviço de e-mails em massa administrado por sua subsidiária Arara."
cover: "/assets/covers/vazamento-do-arara-message-no-japao.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A japonesa Paycloud Holdings, em divulgação protocolada em 4 de dezembro, anunciou os resultados de uma investigação externa sobre o vazamento do Arara Message, serviço de e-mails em massa administrado por sua subsidiária Arara. Disse que o balanço final dos dados roubados chega a 82.035.384 endereços de e-mail pertencentes a 369 empresas clientes e que o ponto de partida foi uma falha de injeção de SQL (comandos maliciosos digitados em um campo que um banco de dados lê e executa).

### Como o vazamento aconteceu

Segundo a empresa, um terceiro explorou uma falha de injeção de SQL nos servidores do serviço e obteve as credenciais de login de cada servidor, depois as usou para entrar nos ambientes das empresas clientes e extrair o conteúdo dos bancos de dados. O site japonês Cybersecurity.com, citando a divulgação, deu uma cronologia: acessos suspeitos de serem reconhecimento foram detectados em 27 de outubro; mensagens suspeitas enviadas pela plataforma de distribuição e a extração de dados foram confirmadas em 28 de outubro, dia em que o ambiente compartilhado foi desligado. Dados foram extraídos dos ambientes dos clientes entre 29 e 30 de outubro, e o serviço foi totalmente suspenso em 31 de outubro segundo o site, enquanto a divulgação da empresa diz que a suspensão começou em 28 de outubro.

### O volume dos dados

Segundo o site, os endereços roubados incluíam 47.044.397 endereços com dados adicionais e 34.990.987 endereços sem outros dados. Os campos de dados variam por empresa e incluem nomes, gêneros, datas de nascimento, números de telefone, números de membro e endereços, e a empresa disse que registros como destinatários de distribuição também foram afetados. O site explicou que o número conta endereços, não pessoas, e que números de cartão de crédito não estão incluídos porque a empresa não os guarda. A contagem passou dos 81.329.467 anunciados no relatório de 6 de novembro para 82.035.384 hoje, uma alta de cerca de 710.000. O Nikkei disse que a empresa anunciou que, em 6 de dezembro, o número estava fixado.

### Depois do vazamento

A empresa disse que descartará os servidores afetados sem reutilizá-los, reconstruirá todos os servidores do zero e separará os sistemas de gerenciamento dos ambientes dos clientes. Novas contas serão emitidas para o console de administração e as APIs, a verificação de identidade no login será reforçada, as listas de destinatários só serão guardadas no momento do envio e apagadas depois, e o prazo de guarda dos logs de erros de entrega será reduzido. Prevê reiniciar o serviço aos poucos em um novo ambiente a partir de 8 de dezembro. Segundo o site, até cerca de 7,13 milhões de mensagens suspeitas que se passavam por empresas de cartão de crédito foram enviadas entre 28 e 30 de outubro, e nenhum outro dano secundário foi anunciado, até onde foi possível verificar.

Minha opinião: o incidente lembra que os serviços de e-mail em massa reúnem os dados de dezenas de empresas em um só lugar, de modo que qualquer falha em seus servidores vira um vazamento amplo. Se você é cliente de uma empresa japonesa que usou esse serviço, trate qualquer mensagem que se passe por instituição financeira como suspeita até verificá-la no site oficial.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
