---
title: "A palavra-passe foi capturada durante a navegação: o que o aviso da Cdiscount diz de facto"
date: "2026-12-18"
category: "Vazamentos de dados"
slug: "a-palavra-passe-foi-capturada-durante-a-navegacao-o"
summary: "A 15 de dezembro a empresa francesa de comércio eletrónico Cdiscount enviou aos clientes uma carta a dizer que o seu site tinha sido alvo de um ciberataque que levou ao roubo de dados pessoais. A carta, vista pela franceinfo da Radio France, diz que os serviços de cibersegurança da Cdiscount detetaram que o site «foi alvo de um ato malicioso externo», e que «os dados que introduziu ao navegar no nosso site podem ter…"
cover: "/assets/covers/a-palavra-passe-foi-capturada-durante-a-navegacao-o.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A 15 de dezembro a empresa francesa de comércio eletrónico Cdiscount enviou aos clientes uma carta a dizer que o seu site tinha sido alvo de um ciberataque que levou ao roubo de dados pessoais. A carta, vista pela franceinfo da Radio France, diz que os serviços de cibersegurança da Cdiscount detetaram que o site «foi alvo de um ato malicioso externo», e que «os dados que introduziu ao navegar no nosso site podem ter sido capturados por um terceiro».

Os dados em causa, segundo a carta: nomes, apelidos, datas de nascimento, moradas postais, endereços de email e palavras-passe. A empresa diz que «os seus dados bancários não são afetados por este incidente» mas não indica quantos clientes estão envolvidos. Acrescenta que «todas as ações de segurança necessárias foram implementadas de imediato: o incidente está resolvido e o site está seguro. Já redefinimos a sua palavra-passe». Diz que os dados «podem ser usados em tentativas de fraude e phishing», e que o incidente «será notificado» à CNIL, a autoridade francesa de proteção de dados.

A frase mais importante da carta não é a lista de dados mas a descrição do acontecimento: dados introduzidos ao navegar no site podem ter sido capturados por um terceiro. Isso descreve uma captura no momento da introdução, não uma extração de uma base de dados. A diferença importa para a análise, mesmo que ao cliente pareça o mesmo.

Numa fuga de base de dados, um atacante chega a uma tabela de nomes e palavras-passe guardadas, e as perguntas são sobre armazenamento e hashing. Na captura na introdução, código malicioso a correr dentro das páginas do site registra o que o utilizador escreve antes de ser enviado ao servidor. Isto chama-se web skimming ou skimming de pagamento, é comum em sites de comércio eletrónico, e costuma chegar por um script externo, um plugin comprometido ou uma falha na página de pagamento.

Se essa leitura estiver certa, as perguntas que a empresa se deve fazer são mais amplas do que «quem entrou?». Quantos dias esteve o código a correr? Que páginas exatamente: só o login, a criação de conta ou o pagamento? E os dados foram capturados ao escrever ou ao submeter, porque isso decide se dados de cartão passaram pela página. A Cdiscount diz que os dados bancários não são afetados, o que é perfeitamente possível se o pagamento acontece na página de um prestador externo, mas precisa de confirmação e não de dedução.

### Porque uma palavra-passe importa mais do que um nome e uma morada

O seu nome, morada e data de nascimento têm valor no phishing, mas uma palavra-passe tem valor em tudo o resto. As pessoas reutilizam palavras-passe, e muitas usam uma só para o email, para uma loja e para o banco. Quando a palavra-passe de uma loja sai com um endereço de email, o primeiro movimento do atacante não é fraude contra a loja mas testar a mesma palavra-passe contra email e serviços financeiros, um processo automático e rápido.

Redefinir a palavra-passe é por isso correto mas não suficiente. A resposta completa inclui invalidar sessões abertas, porque quem entrou na conta antes da redefinição pode continuar lá dentro, e dizer ao utilizador o que fazer nas outras contas onde usa a mesma palavra-passe. A carta não diz se as sessões foram invalidadas.

### O email de redefinição é ele próprio uma oportunidade de phishing

Há um detalhe prático que quase toda a cobertura omite: quando uma empresa anuncia uma fuga e pede aos clientes para mudar palavras-passe, criminosos enviam emails imitando a mensagem da empresa e pedindo para «confirmar a conta» ou «mudar a palavra-passe por esta ligação». Como o utilizador espera uma mensagem da empresa, clica.

A regra aqui é uma linha: nunca mude uma palavra-passe a partir de uma ligação numa mensagem, só no site escrito no navegador ou na app oficial. E uma segunda: se uma mensagem pede dados de cartão ou um código com o pretexto de «proteger a conta depois da fuga», não é da empresa, porque nenhuma empresa legítima pede dados de cartão por email.

Não dá número de clientes, nem duração do código, nem relato de como foi encontrado, nem declaração sobre se o regulador foi notificado no prazo legal. A notificação à CNIL está no futuro («será notificada»), o que significa que a carta aos clientes chegou antes da notificação formal. Isso é permitido pela lei europeia quando o atraso é justificado, mas vale a pena acompanhar.

O número que falta não é uma formalidade. Determina a escala do risco, se o incidente merece uma declaração no site da empresa e não apenas um email, e se os reguladores abrem investigação. Uma empresa que não dá número deixa o cliente julgar sem informação.

Cinco passos por ordem. Primeiro, mude a palavra-passe da Cdiscount no próprio site, não numa ligação. Segundo, mude a mesma palavra-passe em todos os outros sítios onde a usa, sobretudo no email. Terceiro, ative a verificação em dois passos no email e na conta bancária. Quarto, conte com phishing que leva o seu nome e talvez um número de encomenda, e não clique em nada. Quinto, reveja os extratos do cartão nas próximas semanas e denuncie qualquer operação que não reconheça.

O incidente lembra que a página de pagamento não é uma página comum. Qualquer script externo carregado ali é uma porta, qualquer plugin antigo da loja é uma porta, e qualquer acesso ao sistema de gestão de conteúdos pode pôr código na página. Os retalhistas que querem proteger clientes precisam de três práticas: inventariar os scripts que correm na página de pagamento e revê-los com regularidade, vigiar as páginas para mudanças inesperadas e fixar uma política de segurança de conteúdos que bloqueie scripts de fontes desconhecidas. Nada disto evita um incidente, mas encurta-o de semanas para horas, e a diferença entre uma semana e uma hora é a diferença entre algumas centenas e algumas centenas de milhares de palavras-passe.

Mais neste site: a Proteção Avançada da Google, o Redmi Note 18 e o Galaxy S26 Defence.

Também em árabe: النسخة العربية · e em inglês: English version.
