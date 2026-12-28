---
title: "A função de envio de ficheiros era a porta: a fuga da Montbell e os quatro dias entre o roubo e a descoberta"
date: "2026-12-20"
category: "Vazamentos de dados"
slug: "a-funcao-de-envio-de-ficheiros-era-a-porta-a-fuga-da"
summary: "A 8 de dezembro, a empresa japonesa Montbell, de artigos de viagem, anunciou que o seu site sofreu um acesso não autorizado e que dados de clientes foram divulgados, e a 11 do mesmo mês corrigiu o anúncio: a subtração ocorreu duas vezes, a primeira a 3 de dezembro e afetou dados de membros, a segunda a 7 e afetou parte dos dados de cartões, segundo o comunicado da empresa e o resumo do site japonês Sokufo de 16 de…"
cover: "/assets/covers/a-funcao-de-envio-de-ficheiros-era-a-porta-a-fuga-da.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

A 8 de dezembro, a empresa japonesa Montbell, de artigos de viagem, anunciou que o seu site sofreu um acesso não autorizado e que dados de clientes foram divulgados, e a 11 do mesmo mês corrigiu o anúncio: a subtração ocorreu duas vezes, a primeira a 3 de dezembro e afetou dados de membros, a segunda a 7 e afetou parte dos dados de cartões, segundo o comunicado da empresa e o resumo do site japonês Sokufo de 16 de dezembro. O número anunciado é de cerca de 4,39 milhões de registos, que depois de retirar duplicados correspondem a cerca de 3,12 milhões de pessoas.

A causa revelada pela empresa é a parte que merece atenção: uma falha na função de envio de ficheiros do site. Essa função não é um ornamento, é uma necessidade numa loja que vende seguros, programas de viagem e encomendas especiais, porque o cliente precisa de enviar um documento ou uma fotografia. Mas é ao mesmo tempo o único lugar do site onde um visitante escreve um ficheiro no disco do servidor, o que significa que a fronteira entre «conteúdo» e «código» passa a ser uma questão de configuração e não de intenção.

A condição técnica que torna este tipo de falha recorrente é simples: o servidor tem de decidir se o ficheiro enviado é uma imagem ou um documento, decidir onde é guardado e decidir se pode ser executado. Quando o ficheiro é guardado numa pasta onde o servidor pode executar o seu conteúdo, ou quando se aceita um tipo de ficheiro que não se esperava, o envio transforma-se em execução. A empresa não publicou detalhes técnicos sobre a forma da falha, e essa falta impede outras de saber se estão expostas.

A cronologia é o segundo capítulo do incidente. Segundo o resumo, a empresa descobriu o acesso não autorizado a 7 de dezembro, mas a primeira subtração foi a 3. Ou seja, passaram quatro dias entre a saída dos dados e a sua descoberta, e a segunda subtração ocorreu no próprio dia da descoberta, o que significa que o atacante ainda estava ativo quando a empresa começava a investigar.

O grupo que acredita estar fora da lista é aqui o mais importante. O comunicado diz que os afetados são quem foi membro do «clube Montbell» entre 1 de outubro de 2015 e 3 de dezembro de 2026, e todos os que apresentaram um pedido ou fizeram uma diligência no site. Isso inclui quem o fez através do portal Furusato Nozei, o sistema japonês de donativos fiscais locais em que o doador entrega os seus dados para receber presentes de municípios rurais. O resultado é que municípios como Happo e Oyama publicaram avisos aos seus residentes, embora os dados não tenham sido roubados dos sistemas dos municípios mas de uma loja privada.

O que foi divulgado merece detalhe porque determina o tipo de risco seguinte. Segundo o comunicado, inclui nome, morada, telefone, sexo, data de nascimento, email, número de cliente, identificador de acesso, número de pontos e a palavra-passe guardada num formato não reversível. Para quem fez pedidos de Furusato Nozei inclui também a morada registada no registo de residentes. Sobre os cartões, a empresa diz que não guarda o número completo nem o código de segurança, e que o divulgado são os dois primeiros dígitos, os últimos três ou quatro e a data de validade.

O ponto sobre as palavras-passe é o mais importante na prática, porque diz respeito a pessoas a quem a loja não diz respeito. Uma palavra-passe guardada em formato não reversível não se lê diretamente, mas adivinha-se se for fraca, e vem acompanhada de um email. Quem usa a mesma palavra-passe no email ou noutra loja torna-se alvo de uma cadeia que começa numa loja de artigos de viagem e termina na sua conta bancária.

A empresa anunciou medidas que merecem ser lidas como uma confissão: a autenticação em dois passos passou a ser obrigatória depois de ser opcional, o mínimo da palavra-passe subiu de oito para doze caracteres, todos os utilizadores foram desconectados, quem guardou um cartão tem de introduzir os dados de novo, e uma parte grande do site continuou parada depois de reabrir a loja e parte da página de conta a 18 de dezembro. Cada uma dessas medidas podia existir antes do incidente, e o seu preço era conhecido.

A decisão de que um responsável de loja online precisa resume-se a cinco passos. O primeiro: inventariar cada função que aceita um ficheiro do visitante, porque são os pontos de escrita no servidor. O segundo: garantir que os ficheiros são guardados onde nada é executado, e que os tipos aceites são definidos por uma lista e não por uma regra geral. O terceiro: vigiar o que sai do servidor e não apenas o que entra, porque a saída de quatro milhões de registos não é um evento silencioso se houver quem olhe. O quarto: tornar a autenticação em dois passos obrigatória antes do incidente e não depois. O quinto: que a loja publique, depois da correção, uma explicação clara do tipo de falha, porque escondê-la deixa as outras lojas na mesma escuridão.

Há uma lição sobre os municípios pequenos. Um portal de donativos de uma loja privada tornou-se caminho para os dados dos residentes de um município, e o município não tem contrato com a loja nem sabe como ela guarda os seus dados. É um modelo que se repete: uma instituição pública pequena usa uma plataforma privada para recolher dados de cidadãos, e fica responsável por informar e incapaz de controlar.

O que não se sabe: se as palavras-passe divulgadas foram usadas, se alguém conhece com precisão a causa da falha, e quantos requerentes de Furusato Nozei foram afetados. O que está estabelecido é que uma função de envio de ficheiros foi a entrada, que passaram quatro dias entre o roubo e a descoberta, que medidas que podiam estar de pé antes do incidente se tornaram obrigatórias depois, e que dados de municípios rurais estavam guardados numa loja privada.

Mais neste site: a multa de 2,7 milhões a uma empresa de entregas, as oito falhas do MiCollab e o backdoor dos roteadores.

Também em árabe: النسخة العربية.
