---
title: "ServiceNow: sair da sandbox significa que a plataforma da empresa passou a ser um servidor para quem pedir"
date: "2026-12-19"
category: "Vulnerabilidades"
slug: "servicenow-sair-da-sandbox-significa-que-a-plataforma"
summary: "A 17 de dezembro, a ServiceNow publicou três avisos de vulnerabilidades na sua plataforma de inteligência artificial, um deles com nota 9,3 em 10, e disse que «observou exploração limitada» antes da correção, e que os clientes identificados como afetados foram notificados diretamente, segundo o registo da vulnerabilidade publicado pela própria empresa como autoridade de numeração, e o que o The Hacker News noticiou…"
cover: "/assets/covers/servicenow-sair-da-sandbox-significa-que-a-plataforma.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A 17 de dezembro, a ServiceNow publicou três avisos de vulnerabilidades na sua plataforma de inteligência artificial, um deles com nota 9,3 em 10, e disse que «observou exploração limitada» antes da correção, e que os clientes identificados como afetados foram notificados diretamente, segundo o registo da vulnerabilidade publicado pela própria empresa como autoridade de numeração, e o que o The Hacker News noticiou no dia seguinte. A vulnerabilidade tem o número CVE-2026-138442, a sua classificação técnica é «fuga da sandbox», e significa que um utilizador sem conta pode contornar as restrições da sandbox e executar código na versão afetada.

A condição técnica que o permitiu merece ser entendida antes de tudo o resto. As plataformas de trabalho low-code funcionam com um princípio: o cliente escreve pequenos scripts dentro da plataforma para personalizar um fluxo de trabalho ou um cálculo, e a plataforma executa-os num ambiente isolado para que esse script não alcance o que não lhe pertence. A sandbox não é uma função acrescentada, é a condição que permite deixar milhares de clientes escrever código sobre a mesma infraestrutura.

A classificação da vulnerabilidade no MITRE esclarece de onde veio a falha: «uso de uma entrada controlada externamente para escolher classes ou código», ou seja reflexão insegura. Isso significa que o problema não está no código escrito mas no caminho por onde passa a entrada até o sistema decidir que classe carregar. Quem controla essa escolha pode pedir que se carregue o que não estava previsto, e quando isso acontece dentro de um ambiente que se supõe isolado, a pergunta é: isolado de quê.

A resposta prática a essa pergunta é o que torna a vulnerabilidade perigosa. A versão sobre a qual corre a plataforma não é uma aplicação separada, é o lugar onde ficam os tiques de suporte, os fluxos de aprovação, os dados de empregados e por vezes integrações com outros sistemas cujas chaves transporta. A sandbox separa «um script do cliente» de «os dados do próprio cliente»; quando se sai dela, não fica separação.

A empresa disse que emitiu a atualização para as versões alojadas nela, que a entregou aos seus parceiros e aos clientes que gerem as suas próprias versões, e convidou estes a aplicar a atualização ou a subir para uma versão corrigida. Aqui aparece a diferença prática entre os dois tipos de cliente: quem trabalha numa versão alojada na empresa recebeu a correção sem fazer nada, e quem gere a sua própria versão não recebeu mais do que um aviso. O grupo que pensa que «o fornecedor trata da segurança» é o segundo neste caso, e é o que deve ler a tabela e não a notícia.

Os três avisos não eram sobre uma só vulnerabilidade, e isso também merece atenção. Com a crítica, a empresa corrigiu uma falha de controlo de acesso com 6,9 que em certas condições permite criar, alterar ou apagar dados da versão com uma autoridade que excede o previsto, e outra com 8,7 na conversão de texto enriquecido que permite executar conteúdo textual no navegador de outro utilizador que visite uma página afetada. A segunda é a mais perigosa em uso prático depois da primeira, porque atua sobre o utilizador e não sobre o servidor: um empregado abre um link e passa a ser uma sessão.

A empresa não disse quando começou a exploração, nem quantas organizações foram afetadas, nem se as tentativas tiveram êxito. Essa lacuna não é um detalhe jornalístico num incidente deste tipo, porque o cliente que lê «exploração limitada» não sabe se está dentro do «limitado». A mesma fórmula, «número limitado», repetiu-se esta semana noutros incidentes, e é uma fórmula que protege o fornecedor mais do que serve o cliente.

A decisão de que o cliente precisa resume-se a quatro passos. O primeiro, saber que tipo de versão tem: alojada ou gerida por ele, e depois verificar o número da correção e não a data da última atualização. O segundo, o mais importante, supor que toda a plataforma que permite código do cliente esteve alguma vez exposta a algo, e que a correção fecha o caminho e não apaga o rasto, por isso há que procurar tarefas, scripts ou utilizadores que ninguém conhecia. O terceiro, rodar as chaves que a plataforma transporta para outros sistemas, porque sair da sandbox significa alcançar o que a plataforma conhece. O quarto, rever quem pode escrever código na plataforma em primeiro lugar, porque cada autor de código é uma fonte de entrada.

Há uma lição sobre a pontuação. A nota 9,3 aqui é calculada com o padrão da versão quatro, e não se compara diretamente com as notas da versão três que se publicam na maioria dos avisos, e isso faz alguns leitores pensar que o número é menor do que o clássico 10. A conclusão é que o número é um indicador e não um veredicto: uma vulnerabilidade que permite executar código sem conta numa plataforma que guarda dados da empresa está no mais alto do possível, seja qual for o número impresso.

O grupo que pensa estar a salvo é a organização que não considera a sua plataforma «um sistema crítico» mas uma ferramenta de fluxo de trabalho. Uma plataforma que guarda tiques, aprovações e dados de empregados é na verdade o registo de operações da empresa, e muitas organizações não a incluem no âmbito da correção de emergência porque não é «o servidor». O incidente diz que ao atacante não interessa a sua classificação interna.

O que continua desconhecido: quantas versões foram afetadas, se saíram dados e quem explorou a vulnerabilidade. O que está estabelecido é que uma grande empresa corrigiu uma fuga de sandbox numa plataforma que guarda o código dos seus clientes, que disse que a exploração foi limitada antes da correção, e que os clientes que gerem as suas próprias versões não obtiveram mais do que um aviso. Isso basta para que cada cliente comece por um inventário: que versão tenho, quem a corrige e quando foi a última vez que verifiquei.

Mais neste site: as 22 falhas da CISA, a falha Cisco com nota 10 e a falha IIS2Bleed.

Também em árabe: النسخة العربية.
