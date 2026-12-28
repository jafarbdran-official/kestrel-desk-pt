---
title: "Sete estados perderam o sistema de folha de pagamento no mesmo dia: quando o salário vira um serviço hospedado de um único fornecedor"
date: "2026-12-12"
category: "Segurança corporativa"
slug: "sete-estados-sem-folha-mesmo-dia"
summary: "Em 8 de dezembro, a CGI detectou atividade cibernética suspeita em um servidor que sustenta sua plataforma CGI Advantage em seu data center de Phoenix. A resposta foi tirar do ar todos os ambientes hospedados do Advantage para conter o incidente."
cover: "/assets/covers/sete-estados-sem-folha-mesmo-dia.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

Em 8 de dezembro, a CGI detectou atividade cibernética suspeita em um servidor que sustenta sua plataforma CGI Advantage em seu data center de Phoenix. A resposta foi tirar do ar todos os ambientes hospedados do Advantage para conter o incidente. O resultado foi a interrupção do processamento de folhas de pagamento e pagamentos em pelo menos sete estados americanos: Arizona, Colorado, Illinois, Iowa, Michigan, Utah e Wyoming, segundo a SC Media e o Axios.

Três dias depois, o quadro mostra a escala da dependência. Na manhã de sexta-feira, 11 de dezembro, Illinois havia restabelecido seu sistema, autoridades do Colorado disseram que os servidores seriam pagos em dia, sem confirmação formal, enquanto os sistemas continuavam fora do ar no Arizona, em Iowa, no Michigan, em Utah e no Wyoming. Iowa divulgou comunicado oficial afirmando ter restabelecido o processamento de pagamentos e que a folha havia sido processada em dia.

Mais alarmante que a queda é o que fizeram as autoridades do Arizona: disseram que estavam rodando a folha com relatórios de duas semanas antes e que alguns contracheques podiam estar errados. Essa frase merece mais atenção que o incidente em si. Passar de "o salário está atrasado" para "o salário está errado" não é detalhe administrativo, é outro problema: uma dedução de previdência não calculada, imposto retido no valor errado, férias ou plano de saúde calculados sobre um número antigo, e um servidor que terá de corrigir tudo depois com o RH e com o fisco ao mesmo tempo.

A causa estrutural aqui não é a fragilidade de um estado, mas a concentração. Sete estados compram o sistema de folha do mesmo fornecedor e o hospedam em um ambiente que esse fornecedor opera em um único data center. A decisão da empresa de tirar do ar todos os ambientes hospedados era razoável do ponto de vista de segurança, mas seu efeito não foi distribuído: cada estado trabalhava no próprio sistema sem saber que o seu e o do vizinho cairiam no mesmo instante.

A condição técnica por trás disso merece explicação. A plataforma em questão não é uma cópia privada por estado em um servidor separado, mas ambientes hospedados que o fornecedor opera em seu data center, muitos compartilhando camadas de serviço únicas: um banco de dados central, um sistema de autenticação, ferramentas de gestão. Quando se encontra atividade suspeita em um servidor que sustenta a plataforma, a primeira pergunta do fornecedor é se o isolamento entre clientes é real ou se a camada compartilhada significa que qualquer dúvida sobre um servidor obriga a desligar todos. O fornecedor escolheu a segunda opção, uma decisão de segurança compreensível que revela que a hospedagem nesses casos não é um serviço separado por cliente, mas um prédio com muitas portas.

A CGI não disse se o atacante chegou a dados, como entrou nem quando os estados restantes voltam. Um porta-voz afirmou que a empresa investiga um incidente que afeta certos clientes do CGI Advantage nos Estados Unidos, que tomou medidas para contê-lo e que trabalha para investigar e restaurar os serviços, sem mais detalhes.

Também ajuda ver o que não parou. A folha de pagamento não é um serviço que se pode suspender por uma semana como o site de uma empresa. Um servidor tem aluguel no começo do mês, um credor que debita uma parcela em dia fixo, uma creche paga semanalmente. Por isso "recuperação em dias" em um acordo de nível de serviço, número que parece aceitável para outros sistemas, aqui não significa o mesmo. Na folha, até um único dia é problema.

O quadro mais amplo que o Axios noticiou aumenta a preocupação: o incidente veio em uma semana que também viu sistemas estaduais de seguro-desemprego tirados do ar por suspeita de ameaças, segundo a Associated Press. Órgãos públicos americanos foram atingidos ao mesmo tempo na camada de pagamentos e na de benefícios, e as duas tocam diretamente a renda das pessoas.

Aqui vale separar quem está realmente exposto de quem pensa estar. O grupo afetado não é "todo morador do estado", mas o servidor público pago pelo sistema hospedado, o fornecedor que espera um pagamento, o aposentado que espera um cheque e o órgão que transfere dinheiro a famílias. O número não está na casa dos milhões, mas o impacto é concentrado e agudo. É uma propriedade recorrente de ataques a prestadores de serviço: o dano não é amplo geograficamente, mas é profundo na vida de um grupo definido.

A decisão que um gestor público ou diretor financeiro deveria tirar disso não é "nosso fornecedor é seguro?", porque essa pergunta não tem resposta de sim ou não, mas três práticas: temos um procedimento de folha que funcione sem o sistema hospedado, ele foi realmente ensaiado, e quanto tempo leva para produzir um arquivo de folha correto sem o sistema? Essas três se respondem em um documento escrito antes do incidente, não no terceiro dia da queda.

Uma quarta pergunta é do fornecedor: o que exatamente vocês farão na primeira hora? A diferença entre um fornecedor que desligou todos os ambientes para conter e outro que desligou só os afetados é uma diferença de engenharia, mas aparece às pessoas como diferença em quantos estados pararam de pagar salários. Os compradores deveriam exigir esse detalhe no contrato: o isolamento entre clientes é real ou é isolamento no papel?

Para um servidor afetado, o melhor passo é guardar o contracheque anterior, revisar o seguinte linha por linha e não só o total, pedir correção por escrito se uma dedução ou imposto estiver errado e avisar o empregador se um pagamento automático vai voltar por causa do atraso. Passos pequenos, mas que transformam uma possível perda financeira em registro documentado.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
