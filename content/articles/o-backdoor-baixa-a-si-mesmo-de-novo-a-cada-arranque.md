---
title: "O backdoor baixa a si mesmo de novo a cada arranque: como o roteador virou o pior aparelho da rede"
date: "2026-12-20"
category: "Vulnerabilidades"
slug: "o-backdoor-baixa-a-si-mesmo-de-novo-a-cada-arranque"
summary: "Em 18 de dezembro, os laboratórios FortiGuard da Fortinet publicaram uma análise de uma campanha contra gateways DCN DCME-720 e roteadores Tenda AC18. Disseram que a observaram em outubro contra alvos no Vietnã, Brasil, Índia, África do Sul e Indonésia, e que os atacantes instalaram um backdoor chamado VShell, escrito em Go, segundo a própria análise e o resumo da plataforma Defender Daily."
cover: "/assets/covers/o-backdoor-baixa-a-si-mesmo-de-novo-a-cada-arranque.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A ideia técnica que diferencia esta campanha não é o backdoor, mas a forma de permanecer. Segundo a análise, um script chamado canary.sh baixa a versão adequada ao processador do aparelho, guarda-a num arquivo oculto e a executa. Depois acrescenta um comando ao arquivo rc.local do sistema, o arquivo que executa os seus comandos a cada arranque. O novo comando baixa o próprio script por TFTP sempre que o aparelho é ligado.

Isso significa que reiniciar não é um remédio, mas parte do ciclo de infeção. O administrador que vê um aparelho suspeito e o reinicia para voltar a um estado limpo dá ao atacante uma nova oportunidade de descarregamento. O arquivo que leva o comando é pequeno, e o comando em si não parece estranho num aparelho de rede, porque os aparelhos antigos dependem de facto de TFTP para atualizar e configurar. É aí que está a diferença entre um backdoor comum e um que usa as ferramentas legítimas do aparelho contra o seu dono.

As vulnerabilidades usadas são conhecidas, e é a segunda lição. A campanha começou por explorar a CVE-2025-9387 nos gateways DCN e passou depois à CVE-2023-30135 nos roteadores Tenda. A segunda merece uma pausa porque, segundo a Fortinet, é a mesma vulnerabilidade registada sob outros sete números em muitos modelos Tenda. Ou seja, a organização que verifica «já corrigi este número?» pode responder que sim e não ter corrigido a vulnerabilidade, porque ela tem oito nomes.

As funções do backdoor descrevem o que o atacante quer de facto: uma shell de comandos remota, acesso a ficheiros e o desvio de tráfego HTTP, TCP e UDP para serviços dentro da rede interna. Do roteador não se rouba nada, usa-se como ponte. E é um lugar ideal para uma ponte: conhece todas as redes internas, ninguém vigia o seu tráfego e ninguém lhe pergunta para onde vai.

A análise diz que a ferramenta está cifrada e ofuscada com a ferramenta garble, que esconde os detalhes dos programas em Go, que a configuração está cifrada com AES e que tem 27 comandos, entre eles executar comandos, tirar capturas de ecrã, carregar módulos em memória, alterar datas de modificação, apagar-se a si mesma e enviar dados para armazenamento na nuvem. Essa lista não é uma lista de capacidades mas de prioridades: quem escreve 27 comandos investe tempo, e quem investe tempo planeia ficar.

Os setores visados, segundo a análise, incluem tecnologia, indústria transformadora, construção, administração pública, fornecedores de serviços de segurança geridos, saúde, transportes, logística e agricultura. Essa distribuição mostra que a campanha não foi um ataque a um setor concreto mas uma procura de aparelhos expostos. E aparelhos expostos existem em todos os setores, porque todos compram roteadores baratos e deixam o painel de administração aberto à internet.

O grupo que se julga a salvo é a organização que olha para o roteador como «uma caixa do fornecedor de serviço». Muitas pequenas empresas alugam uma linha e recebem um aparelho com a configuração do fornecedor. Não sabem a palavra-passe do painel de administração, nem a obrigação de o atualizar, nem quem é o seu dono. Quando o aparelho é infetado, não há na empresa quem saiba que é um aparelho seu.

A decisão de que um responsável de rede precisa resume-se a cinco passos. O primeiro: inventariar os aparelhos que estão na fronteira e não são de um modelo conhecido dentro de um ciclo de atualização, e determinar quem é responsável por os atualizar. O segundo: retirar os painéis de administração da internet, uma medida que trava a maioria destas campanhas mais do que qualquer correção. O terceiro: verificar o rc.local à procura de qualquer comando que baixe um ficheiro por TFTP, porque essa é a assinatura mais clara da campanha. O quarto: não aceitar o reinício como remédio, mas substituir o aparelho ou reinstalar o seu sistema a partir de uma cópia limpa. O quinto: tratar os aparelhos que já não recebem atualizações como aparelhos a substituir, não como aparelhos a adiar. E o sexto: bloquear os domínios e endereços dos servidores publicados na análise e registá-lo na base de bloqueio antes que se esqueça, porque a campanha não termina num só aparelho.

Há uma lição sobre a medição. A organização que conta as suas vulnerabilidades por números vai acreditar que tem três, quando está na verdade diante de uma só com oito nomes. A medida certa não é o número de identificadores mas o número de produtos que já não recebem atualizações, porque essa é a lista que cresce sozinha.

O que não se sabe: quantos aparelhos estão infetados, quem está por trás da campanha, se continua e se a DCN ou a Tenda publicaram uma atualização. A análise não diz nada disso e limita-se a mencionar as versões de firmware que viu atacadas. O que está estabelecido é que roteadores e gateways antigos se tornaram pontes para redes internas, que o backdoor se baixa de novo a cada arranque e que quem tem um aparelho sem atualização tem uma vulnerabilidade sem fim.

Mais neste site: as 22 falhas da CISA, a fuga da sandbox da ServiceNow e o gateway LiteLLM.

Também em árabe: النسخة العربية.
