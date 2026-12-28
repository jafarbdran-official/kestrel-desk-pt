---
title: "Alberta: 350 mil pessoas em sistemas de teste e números que não se podem mudar"
date: "2026-12-28"
category: "Vazamentos de dados"
slug: "alberta-test-systems-breach"
summary: "O governo da província canadiana de Alberta diz que um incidente de segurança lhe foi comunicado a 12 de dezembro, que uma investigação confirmou que alguém entrou sem autorização em sistemas governamentais, roubou informação e publicou parte dela online, e que o exposto pode incluir nomes, datas de nascimento, moradas, números de cartão de saúde de Alberta e números de seguro social, com até cerca de 350 mil…"
cover: "/assets/covers/alberta-test-systems-breach.webp"
tags: ["Tecnologia", "Vazamentos de dados"]
---

O detalhe que distingue este incidente dos outros deste mês é o tipo de sistema em que os atacantes entraram. Segundo a CBC a 22 de dezembro, o alvo foram os sistemas de desenvolvimento e teste do governo, que contêm uma mistura de dados reais e fictícios. O governo diz que os atacantes chegaram a 500 gigabytes de dados.

Essa frase merece leitura lenta, porque descreve um erro comum e não um acidente. Um ambiente de teste é construído para correr sistemas antes de entrarem em produção, e o programador precisa de dados realistas para testar, por isso tira uma cópia da produção. A cópia fica, é duplicada em servidores menos vigiados, onde o registo, a monitorização e as correções são mais leves, porque «não é produção». Depois descobre-se que a cópia contém números de cartão de saúde e de seguro social reais, que a proteção é mais fina e que ninguém estava a olhar.

Quem está realmente exposto? Não só quem aparece na lista. Os números de cartão de saúde e de seguro social no Canadá não são palavras-passe e não mudam quando são roubados. Quem perdeu o seu passa anos a explicar porque tem de verificar a identidade duas vezes, porque um funcionário não abre um processo, porque aparece um alerta sempre que tenta abrir uma conta. O dano não chega no dia da fuga, chega sempre que lhe pedem para provar que é quem é.

Há uma segunda camada de exposição: quem trabalha nesses sistemas. As equipas que constroem ambientes de teste são medidas por prazos de entrega, não por quantos campos reais deixaram numa base de dados. Quem aprova a produção não aprova o ambiente de teste. Por isso a pergunta «quem permitiu dados reais ali» não tem dono na maioria das organizações, e por isso persiste.

A decisão de que um responsável técnico ou de proteção de dados precisa começa por três perguntas que podem ser feitas hoje. Primeira: quantas cópias de dados de produção existem fora da produção, onde estão e quem lhes pode chegar. Segunda: usamos técnicas que mantêm os dados úteis para testar sem os manter reais, como geração sintética, ocultação ou cifragem, já práticas e não teóricas. Terceira: o ambiente de teste está coberto por monitorização, alertas e correções como a produção, ou é uma exceção permanente.

Uma quarta decisão diz respeito ao aviso, e é aí que o caso canadiano mostra a sua verdadeira face. O The Globe and Mail noticiou a 23 de dezembro que os afetados só serão avisados no ano novo, cerca de três semanas depois de o incidente ser descoberto. Pode haver uma razão processual legítima, como a necessidade de identificar nomes com precisão e evitar avisar quem não foi afetado. Mas o intervalo de tempo nestes casos é a diferença entre um cidadão preparado para uma chamada suspeita e um que lhe responde.

O contexto que torna este incidente menos atípico do que parece: uma análise citada pela CBC da empresa de inteligência de dados S2W concluiu que 5.984 organizações tiveram infeções por ransomware publicadas em sites de fugas no primeiro semestre de 2026, mais 1.555 do que no primeiro semestre de 2025, com 44 novos grupos no mesmo período. O grupo que reivindicou o ataque à Alberta, chamado Azur, não tinha perfil público antes deste mês, reivindicou outros ataques no mesmo período e descreve-se como um coletivo movido exclusivamente pelo interesse financeiro e sem interesse em publicidade.

Essa descrição merece uma pausa, porque muda a expectativa. Um grupo que não quer publicidade quer pagamento e não precisa de publicar tudo o que levou para provar que é sério. O que significa que o pior resultado não é o que foi publicado, mas o que ainda não foi.

E devemos dizer o que as fontes oficiais não dizem: nenhum detalhe sobre como se entrou, nada sobre quanto tempo os atacantes ficaram e nenhuma decomposição entre quantos tiveram dados publicados e quantos podem estar afetados. O governo diz que os números podem mudar, o que significa que o número atual é uma estimativa, não uma contagem.

Uma pergunta simples que qualquer organização pode fazer a si mesma esta noite: se alguém entrasse nos nossos sistemas de teste, o que encontraria? Na maioria das organizações ninguém sabe a resposta, e esse é o problema.

A lição para além de Alberta: o pior lugar para dados reais é o lugar que ninguém vigia porque «não é produção». E os dados que não se podem mudar, como os números de seguro, merecem ficar fora dos ambientes de teste por decisão, não por conselho.
