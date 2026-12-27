---
title: "WhatsApp no iPhone: uma conta a enviar mensagens em seu nome, a lista de dispositivos ligados limpa e nenhum aviso"
date: "2026-12-27"
category: "Vulnerabilidades"
slug: "whatsapp-zero-click-ios16"
summary: "Em poucos dias de maio de 2026, pessoas em Itália começaram a receber mensagens de conhecidos a perguntar: porque é que me pedes uma transferência? A pergunta era justa, porque as mensagens vinham mesmo dos seus números, das suas próprias contas de WhatsApp, e eles não tinham escrito nada. Mais estranho era que, ao abrir a secção de dispositivos ligados, não encontravam nenhum aparelho desconhecid"
cover: "/assets/covers/whatsapp-zero-click-ios16.webp"
tags: ["WhatsApp", "iPhone", "zero cliques", "Apple", "segurança de telefones", "fraude financeira"]
---

Em poucos dias de maio de 2026, pessoas em Itália começaram a receber mensagens de conhecidos a perguntar: porque é que me pedes uma transferência? A pergunta era justa, porque as mensagens vinham mesmo dos seus números, das suas próprias contas de WhatsApp, e eles não tinham escrito nada. Mais estranho era que, ao abrir a secção de dispositivos ligados, não encontravam nenhum aparelho desconhecido, nenhuma sessão nova, nenhum rasto de quem entrou. Uma conta a funcionar de outro lugar, e um ecrã a dizer que está tudo normal.

Esses casos chegaram à Forenser, empresa italiana de informática forense, que publicou a sua análise a 22 de maio de 2026, e foram depois retomados por organismos nacionais: o centro nacional de cibersegurança de Espanha publicou uma análise a 28 de agosto de 2026, uma agência tailandesa emitiu um alerta a 26 de maio de 2026, e meios especializados no acompanhamento de vulnerabilidades seguiram o caso.

### O que a investigação encontrou

A Forenser reuniu casos semelhantes até um ponto notável. Todos eram iPhone, do 8 ao 14, incluindo X, XR, XS, 11, SE, 12 e 13, todos com alguma versão do iOS 16. Os atacantes escreveram apenas a contactos recentes, ou seja a quem o titular tinha falado no período anterior, e não chegaram a conversas antigas ou arquivadas. Pediram transferências bancárias. E nenhum dos titulares relatou ter feito algo que permitisse o acesso: nem código lido, nem código de verificação partilhado, nem aparelho emparelhado.

É isso que separa o caso da técnica conhecida como emparelhamento fantasma, em que o atacante convence a vítima a ler um código ou a enviar um código de verificação. Aqui não há ação da vítima, e por isso a análise concluiu tratar-se de um ataque de zero cliques, ou seja, a exploração ocorre antes de o utilizador ver algo que possa recusar.

A prova técnica veio dos registos do sistema numa cópia forense de um aparelho. Os analistas encontraram nos registos do WhatsApp uma sequência contínua de eventos de ressincronização, como se a aplicação renegociasse a sessão com os servidores do WhatsApp vezes sem conta. Não é comportamento normal, é o rasto de dois extremos a competir pela mesma sessão, o telefone do dono e outra sessão a tentar manter-se aberta. Ao lado disso apareceram erros ligados ao processamento de imagens, um detalhe que levaria à primeira vulnerabilidade.

### A cadeia em que se baseia a hipótese

A investigação ligou os casos a uma cadeia de duas vulnerabilidades conhecidas, ambas corrigidas em 2025, mas os aparelhos que ficaram numa versão antiga do iOS 16 permaneceram expostos.

A primeira é da Apple, conhecida como CVE-2025-43300, uma escrita fora dos limites de memória no componente ImageIO encarregado do processamento de imagens, ou seja, uma imagem construída com cuidado pode corromper a memória do aparelho. A Apple disse no seu aviso que tinha conhecimento de um relatório segundo o qual o problema poderá ter sido explorado num ataque muito sofisticado contra pessoas específicas. Foi corrigida em atualizações de agosto e setembro de 2025, incluindo uma versão para aparelhos antigos que não podem passar a versões mais recentes do sistema.

A segunda é da WhatsApp, conhecida como CVE-2025-55177, que o aviso da WhatsApp descreve como autorização incompleta das mensagens de sincronização de dispositivos ligados na aplicação para iPhone antes da versão 2.25.21.73, e antes da 2.25.21.78 na aplicação de empresa e na do Mac, e que poderá ter permitido a um utilizador sem relação com a conta desencadear o processamento de conteúdo a partir de um endereço escolhido pelo atacante no aparelho visado. A WhatsApp acrescenta que avalia que esta vulnerabilidade, combinada com uma vulnerabilidade ao nível do sistema operativo nas plataformas Apple, poderá ter sido explorada num ataque sofisticado contra utilizadores específicos.

Leia as duas frases juntas: uma falha que empurra o aparelho a processar conteúdo e uma falha no processamento de imagens que se transforma em corrupção de memória. É isso que significa cadeia nesta classe de ataques, onde uma falha não basta e duas são combinadas para ultrapassar um passo que antes protegia o utilizador.

### Porque não apareceu um aparelho desconhecido

Este é o ponto que confunde a vítima e facilita negar o incidente. A secção de dispositivos ligados está feita para mostrar sessões emparelhadas de forma conhecida, e aqui a sessão não foi registada como dispositivo ligado no sentido habitual, apareceu nos registos como competição pela mesma sessão. A ausência de um aparelho desconhecido não é prova de inocência, é parte do modo de funcionamento, e a lição prática é que a ausência de rasto não é segurança.

### Quem está realmente exposto

O primeiro exposto é quem tem um iPhone do 8 ao 14 com iOS 16 e não atualizou nem o sistema nem a aplicação. Não é um grupo pequeno: aparelhos como o iPhone 8 e o iPhone X não podem passar a versões recentes do sistema da Apple e ficam no ramo 16, e é exatamente por isso que a Apple publicou uma atualização para esse ramo em setembro de 2025. Um aparelho antigo não é apenas um aparelho lento, é um que deixa de receber correções a menos que o dono decida instalá-las.

O segundo grupo é quem pensa que isto é assunto de Itália. Os casos foram registados em Itália porque uma empresa italiana de investigação os reuniu, não porque o ataque seja italiano. As vulnerabilidades eram conhecidas em todo o mundo, e a situação dos aparelhos antigos na região árabe não é diferente de qualquer outro lugar.

Não estão expostos no mesmo sentido os utilizadores de um iPhone recente com sistema e aplicação atualizados, e os utilizadores de Android, porque a cadeia descrita diz respeito à plataforma da Apple e à aplicação nela. Isso não torna o Android seguro contra tudo, apenas que este ataque concreto não lhe é aplicável.

### O que o utilizador faz hoje

Primeiro e acima de tudo, atualizar o sistema e a aplicação. Atualizar só o WhatsApp não basta se a primeira falha está no sistema, e atualizar só o sistema não basta se a segunda está na aplicação, e é por isso que o conselho de atualizar ambos se repete.

Segundo, ativar a verificação em duas etapas com um PIN dentro do WhatsApp. Não impede este tipo de exploração, mas impede a consequência mais perigosa depois: que o número seja registado de novo noutro aparelho.

Terceiro, bloquear conversas. A equipa da Forenser observou que as conversas bloqueadas não puderam ser lidas pelo atacante nem escritas aos seus donos, e isso basta para bloquear as que levam informação sensível ou de trabalho.

Quarto, expulsar a sessão não autorizada. A Forenser diz que o que pareceu eficaz nos casos examinados foi atualizar a aplicação ou instalá-la num aparelho novo com uma autenticação nova. É por essa porta que entra a medida que circula entre as pessoas: entrar na conta a partir de um telefone Android e depois voltar ao iPhone, o que no fundo é uma autenticação nova noutro aparelho. O importante é dizê-lo com clareza: a WhatsApp não publicou esta medida como solução confirmada, e a fonte que a descreve é uma investigação forense sobre um número limitado de casos, pelo que se recomenda como precaução e não como garantia, enquanto a atualização do sistema e da aplicação continua a ser a medida confirmada.

Quinto, avisar os contactos. A vítima normalmente não sabe quem recebeu as mensagens, e o melhor é uma mensagem clara: se chegar uma mensagem do meu número a pedir dinheiro, não é minha.

Sexto, para quem recebe o pedido: qualquer pedido de transferência por WhatsApp verifica-se com uma chamada telefónica direta, não respondendo na mesma conversa, porque a resposta pode ser lida pelo atacante sem chegar ao titular. Só este ponto evita muito dano, porque toda a cadeia termina numa transferência.

### O que continua desconhecido

Há três coisas que as fontes disponíveis não conseguem resolver. A primeira, que a WhatsApp não emitiu um comunicado a confirmar que os casos de maio de 2026 são a mesma cadeia corrigida em 2025, e a ligação é por agora uma hipótese técnica construída por uma investigação forense e assumida por um centro nacional de resposta, não uma confirmação da empresa. A segunda, que não foi identificado quem está por trás do ataque e não há atribuição oficial. A terceira, que o que aconteceu depois da entrada não está documentado por completo: se se limitou às conversas recentes, se foram lidas mensagens que nunca se escreveram e se ficou algum rasto após a atualização.

Em 2025, quando a falha foi corrigida, a WhatsApp disse ter notificado menos de duzentos utilizadores que considerava poderem ter sido afetados, e a Apple disse que a exploração era sofisticada e visava pessoas específicas. Isso coloca o ataque na categoria do alvo e não da difusão ampla, uma distinção que importa ao leitor comum: não é todo utilizador que é alvo, mas todo o utilizador pode fechar a porta com uma atualização que custa minutos.
