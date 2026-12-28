---
title: "A Arábia Saudita exige agora cifra resistente à computação quântica: o que significa remover P-256"
date: "2026-12-18"
category: "Privacidade"
slug: "a-arabia-saudita-exige-agora-cifra-resistente-a"
summary: "A 13 de dezembro a Autoridade Nacional de Cibersegurança da Arábia Saudita publicou uma versão atualizada das suas Normas Nacionais de Criptografia, um documento de 52 páginas que substitui a edição de 2020 e fixa os requisitos mínimos de cifra que as entidades nacionais devem cumprir para fins civis e comerciais. O documento não é um aviso sobre uma vulnerabilidade nem um relatório de incidente."
cover: "/assets/covers/a-arabia-saudita-exige-agora-cifra-resistente-a.webp"
tags: ["Tecnologia", "Privacidade"]
---

A 13 de dezembro a Autoridade Nacional de Cibersegurança da Arábia Saudita publicou uma versão atualizada das suas Normas Nacionais de Criptografia, um documento de 52 páginas que substitui a edição de 2020 e fixa os requisitos mínimos de cifra que as entidades nacionais devem cumprir para fins civis e comerciais. O documento não é um aviso sobre uma vulnerabilidade nem um relatório de incidente. Muda a própria regra: a cifra resistente à computação quântica é agora uma exigência, não uma opção futura.

No mesmo dia, o Egito anunciou a sua primeira estratégia nacional de tecnologia quântica para 2027-2030: pelo menos 30 por cento dos sistemas designados do governo e das infraestruturas críticas a funcionar com cifra resistente ao quântico até ao fim de 2030, com uma transição mais ampla até 2035. Juntos, os dois movimentos mostram que a região começa a tratar a computação quântica como assunto de regulação e de compras, e não como tema de conferência.

Quatro mudanças merecem explicação, porque cada uma cria trabalho de engenharia e não uma atualização de software.

Primeiro, a cifra resistente ao quântico é obrigatória. Toda a cifra deve ser segura face a computadores quânticos, usando uma de três abordagens: algoritmos pós-quânticos, chaves pré-partilhadas ou distribuição quântica de chaves. Crucialmente, os novos algoritmos devem ser combinados com algoritmos clássicos aprovados num desenho híbrido; não podem simplesmente substituí-los.

Segundo, são removidas curvas de uso generalizado. As normas apagam as curvas de 256 bits, incluindo P-256 e Curve25519, entre as mais usadas hoje na internet e nas aplicações, e o mínimo passa a curvas de 384 bits.

Terceiro, os algoritmos antigos sobrevivem apenas por compatibilidade. Alguns algoritmos antigos mantêm-se para funcionar com sistemas existentes, o documento diz que serão removidos em versões futuras, e o nível avançado não os aceita.

Quarto, a distribuição quântica de chaves recebe requisitos pela primeira vez: conformidade com normas internacionais reconhecidas, implementação híbrida com algoritmos pós-quânticos, um mecanismo de validação independente e monitorização contínua para detetar interferências no canal. Todos os certificados digitais devem ser assinados com algoritmos resistentes ao quântico, com validade máxima de dois anos para certificados finais no nível base e de um ano no avançado.

O que torna isto urgente e não académico é o que o setor chama colher agora, decifrar depois. Um atacante capaz de intercetar tráfego cifrado hoje não precisa de o quebrar hoje; pode guardá-lo até os computadores quânticos conseguirem. Os dados guardados durante anos são os expostos: registos de saúde, ficheiros de identidade, segredos de Estado, registos de infraestrutura, contratos confidenciais durante uma década. Se a vida do segredo é mais longa do que a da proteção, adiar não é opção.

Para ser claro: computadores quânticos que quebrem a cifra atual à escala ainda não existem. Mas as normas dos novos algoritmos foram publicadas em 2024, e migrar leva anos porque a cifra não é um programa. É uma camada presente em tudo: ligações de sites, redes privadas, certificados, dispositivos de assinatura, cartões de identidade, dispositivos da internet das coisas e assinatura de código.

### O que remover P-256 e 25519 significa na prática

Estas duas curvas são a espinha dorsal das comunicações seguras hoje. Quando uma norma nacional as remove, o afetado não é um site mas tudo o que depende delas: redes privadas virtuais, autenticação entre serviços, identidade de dispositivos, certificados internos, aplicações que chamam os seus servidores. Passar a curvas de 384 bits significa certificados maiores, mais cálculo e possivelmente problemas de desempenho em dispositivos pequenos e em tamanhos de pacote.

É por isso que as normas escolheram o desenho híbrido em vez da substituição direta: correr o algoritmo clássico e o pós-quântico juntos para o sistema não colapsar se um quebrar. O preço é engenharia: chaves maiores, certificados mais longos, mais tempo de processamento e testes de compatibilidade com sistemas antigos. O benefício é que a migração se torna gradual e corrigível, em vez de um único dia em que os serviços quebram.

### Vidas de certificado mais curtas obrigam a automatizar

Reduzir a validade dos certificados finais para dois anos no nível base e um ano no avançado não é uma linha técnica menor. Certificados geridos à mão expiram sempre no pior momento, e muitos incidentes grandes dos últimos anos foram causados por um certificado expirado e não por uma intrusão. Vidas mais curtas obrigam cada organização a automatizar emissão, renovação e monitorização. Quem não o fizer pagará em paragens.

### Dois instrumentos diferentes: regulação saudita, estratégia egípcia

A Arábia Saudita usou regulação vinculativa: normas que as entidades nacionais devem seguir, com dois níveis, uma base equivalente a 128 bits e um avançado equivalente a 256, cada entidade escolhendo pela sensibilidade dos seus dados. O Egito usou estratégia e compras: metas com prazos, uma avaliação nacional de risco quântico no primeiro ano, um roteiro e um ficheiro de algoritmos aprovados, e um inventário de cifra em pelo menos 80 por cento das entidades de governo e instituições estratégicas até ao fim do terceiro ano. Mais importante, o lado egípcio inclui uma condição de compra: as futuras aquisições TIC do governo vão exigir agilidade criptográfica, a capacidade de mudar a cifra sem reconstruir o sistema, caminhos de transição aprovados e atualizações seguras, previstas desde o início para 75 por cento dos novos sistemas e compras estratégicas do governo.

Juntas, as duas mudam a relação entre um organismo público e o seu fornecedor. A pergunta já não é «o seu sistema usa cifra forte?» mas «consegue mudar a cifra do sistema dentro de dois anos sem o substituir?». Um fornecedor que construiu sobre um único algoritmo fixo no produto torna-se um problema para a entidade que o comprou.

Cinco passos, iguais em Riade, no Cairo, no Dubai e em Amã. Primeiro, inventariar a cifra na prática: algoritmos, curvas, chaves e certificados em cada sistema e aplicação, porque a maioria das organizações não sabe o que tem. Segundo, classificar os dados por tempo de vida: um segredo que dura vinte anos precisa de outra proteção do que uma sessão de navegação. Terceiro, começar pelos sistemas que usam as curvas removidas, porque estão mais perto do incumprimento. Quarto, testar o desempenho antes de implementar, porque chaves maiores mostram os seus problemas em dispositivos pequenos e redes estreitas. Quinto, escrever a agilidade criptográfica em cada novo contrato, porque a migração real acontece no contrato, não no anúncio.

A lição regional é que a computação quântica já não é tema de laboratório universitário. É uma cláusula em normas vinculativas e uma linha em concursos públicos. Uma organização que espere até os computadores quânticos estarem prontos terá contratos assinados sobre algoritmos que não pode mudar, e pagará todo o custo da migração de uma vez.

Mais neste site: a Proteção Avançada da Google, o Redmi Note 18 e o Galaxy S26 Defence.

Também em árabe: النسخة العربية · e em inglês: English version.
