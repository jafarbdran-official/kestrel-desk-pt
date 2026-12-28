---
title: "Uma cópia de segurança infetada não é uma cópia de segurança: o que o processo coreano revelou sobre o ataque à LG"
date: "2026-12-18"
category: "Segurança corporativa"
slug: "uma-copia-de-seguranca-infetada-nao-e-uma-copia-de"
summary: "A 17 de dezembro tornou-se público um relatório de incidente da KISA apresentado pela LG Electronics, obtido pelo deputado Kim Jang-kyom, da Comissão de Ciência, TIC, Radiodifusão e Comunicações da Assembleia Nacional. O relatório diz que o ataque de ransomware atingiu não só servidores internos mas também as cópias de segurança destinadas a restaurá-los."
cover: "/assets/covers/uma-copia-de-seguranca-infetada-nao-e-uma-copia-de.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

A 17 de dezembro tornou-se público um relatório de incidente da KISA apresentado pela LG Electronics, obtido pelo deputado Kim Jang-kyom, da Comissão de Ciência, TIC, Radiodifusão e Comunicações da Assembleia Nacional. O relatório diz que o ataque de ransomware atingiu não só servidores internos mas também as cópias de segurança destinadas a restaurá-los. Essa única frase merece um artigo, porque derruba o pressuposto em que muitos gestores baseiam a estratégia: temos cópia de segurança, por isso estamos protegidos.

Não é o incidente da LG Energy Solution que parou a produção em 15 fábricas há duas semanas. É um caso separado da LG Electronics, e o Ministério da Ciência e TIC da Coreia considerou relacionados os incidentes na LG Electronics, na LG CNS e na LG Energy Solution, formando a 11 de dezembro uma equipa conjunta de investigação público-privada.

Segundo o relatório, o ransomware propagou-se através de PCs na nuvem de uma subsidiária para servidores internos e para os PCs na nuvem de trabalho da própria LG Electronics, que são ambientes de trabalho virtuais servidos a partir de um centro de dados central. O relatório afirma que as cópias de segurança de recuperação também foram infetadas.

A cronologia é precisa. A LG Electronics registou o incidente às 20h43 de 7 de dezembro e detetou-o às 21h54, um intervalo de uma hora e 11 minutos. Nessa mesma manhã a empresa tinha comunicado a gestores e empregados que os serviços de PC na nuvem seriam suspensos para inspeções de segurança. A LG CNS, que opera os PCs na nuvem de trabalho nas subsidiárias do grupo LG, viu atividade invulgar num servidor de gestão às 11h42 de 6 de dezembro, cerca de 33 horas e um minuto antes de a LG Electronics registar danos. Depois de descobrir que as palavras-passe de administrador de servidores de gestão e dispositivos de armazenamento tinham sido alteradas, bloqueou e isolou os sistemas afetados. A 7 de dezembro a LG CNS disse que os sistemas de algumas subsidiárias estavam restaurados e a funcionar; nessa noite a LG Electronics sofreu os danos do ransomware.

Trinta e três horas entre uma anomalia num servidor de gestão e danos registados numa subsidiária. Esse intervalo não é um detalhe administrativo; é onde está a falha. Em redes que partilham uma camada de gestão, o risco não está em cada empresa separadamente mas na camada a partir da qual todas são administradas. Um servidor de gestão que guarda as palavras-passe de servidores de gestão e de armazenamento é a chave que abre todas as portas, e quem lá chega não precisa de comprometer cada empresa, só de mudar palavras-passe e mover-se.

É aqui que os PCs na nuvem importam. Um ambiente de trabalho virtual parece ao utilizador uma máquina separada, mas é uma sessão num servidor central. Se essas sessões são administradas ao mesmo nível que os próprios servidores, passar de uma máquina para outra não exige novo phishing, só uma permissão. É por isso que o relatório descreve propagação através de PCs na nuvem de uma subsidiária: o caminho não foi uma falha numa aplicação mas uma confiança excessiva numa camada partilhada.

O achado mais prático é que as cópias de segurança estavam no âmbito da infeção. Isso acontece quando as cópias estão na mesma rede, são administradas com as mesmas contas e ficam em dispositivos acessíveis a partir da mesma consola. Nesse caso a cópia não é uma rede de segurança mas uma segunda cópia do problema.

O teste que separa os dois estados é simples: pode um atacante com direitos de administrador na rede apagar ou cifrar as cópias? Se a resposta é sim, a cópia não é uma cópia em qualquer sentido de segurança. Uma que funciona vive sob autenticação separada, numa conta que não se usa no trabalho diário, idealmente imutável durante um período ou totalmente offline. E o teste real não é «temos uma cópia?» mas «restaurámos a partir dela, de raiz, quanto tempo demorou e evitámos usar a conta de administrador para isso?».

O processo deixa duas perguntas abertas, segundo o relato da DFIR Wire: se a LG Electronics estava entre as subsidiárias cujos sistemas foram restaurados a 7 de dezembro, e se o próprio processo de restauro ajudou a propagar o ransomware. A segunda é totalmente legítima. Voltar a pôr online um sistema cifrado ou comprometido pode reconectá-lo à infraestrutura partilhada, e se a cópia usada no restauro estava infetada, o restauro torna-se reinfeção.

Um plano de recuperação não é por isso um passo técnico mas uma decisão sobre a ordem: que sistema volta primeiro, a que rede se liga, quem verifica que está limpo antes de o ligar e quem tem autoridade para parar o restauro se surgirem novos sinais. As empresas que planeiam a recuperação apenas por importância de negócio descobrem a meio do incidente que a ordem correta é por limpeza, não por importância.

### O que deve fazer uma organização que corre ambientes de trabalho virtuais

Cinco passos, todos possíveis antes de um incidente. Primeiro, separar a camada de gestão dos ambientes virtuais da rede de trabalho e chegar a ela apenas a partir de uma rede de gestão dedicada com autenticação forte. Segundo, não guardar palavras-passe de servidores de armazenamento no mesmo sistema a partir do qual tudo é administrado, porque isso transforma uma brecha numa brecha total. Terceiro, fazer cópias sob autenticação separada, com uma cópia imutável ou offline. Quarto, correr um teste de restauro documentado com tempo medido, porque um plano não testado não é um plano. Quinto, vigiar a cifra massiva, já que o ransomware costuma ser detetado por um padrão: ficheiros a mudar depressa, extensões novas, serviços a parar.

Este incidente não é coreano nem de uma só empresa. A região árabe avança depressa para ambientes virtuais e computação na nuvem em bancos, telecomunicações e governo, e muitos desses projetos correm com um orçamento centrado em desempenho e custo, deixando a camada de gestão como último ponto do contrato. O caso coreano diz que a camada de gestão é o primeiro ponto: quem a controla não precisa de comprometer todos, só de administrar todos. E uma cópia de segurança administrada do mesmo lugar não é uma cópia mas uma promessa que se quebra no pior momento possível.

Mais neste site: a Proteção Avançada da Google, o Redmi Note 18 e a tentativa russa contra contas Signal.

Também em árabe: النسخة العربية · e em inglês: English version.
