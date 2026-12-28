---
title: "Oito falhas num só produto: o servidor de comunicações unificadas tornou-se um terreno de trabalho metódico"
date: "2026-12-20"
category: "Vulnerabilidades"
slug: "oito-falhas-num-so-produto-o-servidor-de-comunicacoes"
summary: "A 18 de dezembro, a agência de cibersegurança dos EUA, CISA, acrescentou dez falhas ao seu catálogo de vulnerabilidades realmente exploradas, oito delas num só produto: MiCollab da Mitel, o servidor de comunicações unificadas que oferece correio de voz, conferências, diretório e integração com outros sistemas, segundo o anúncio da agência publicado no mesmo dia."
cover: "/assets/covers/oito-falhas-num-so-produto-o-servidor-de-comunicacoes.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A 18 de dezembro, a agência de cibersegurança dos EUA, CISA, acrescentou dez falhas ao seu catálogo de vulnerabilidades realmente exploradas, oito delas num só produto: MiCollab da Mitel, o servidor de comunicações unificadas que oferece correio de voz, conferências, diretório e integração com outros sistemas, segundo o anúncio da agência publicado no mesmo dia. As duas restantes estão no plugin de cópias de segurança da Acronis para o ambiente cPanel.

A distribuição em si é a notícia. As oito não são falhas parecidas num só lugar, mas repartidas por quatro componentes: o serviço de conferências de áudio, web e vídeo, o correio de voz unificado, o serviço de cliente MiCollab e a versão virtual do MiVoice. Quando oito falhas de um produto entram numa só remessa, a conclusão razoável não é que o produto seja necessariamente mau, mas que alguém trabalha nele com método: abre um componente, encontra uma falha, passa ao seguinte.

A falha que merece uma pausa não é a injeção de comandos repetida, mas «credenciais embutidas no código». Segundo a descrição da CISA reproduzida num resumo posterior, o serviço de conferências transporta uma conta de serviço integrada no próprio produto, o que permite a um atacante sem autenticação aceder às funções de conferência, criar e agendar conferências e aceder aos seus metadados. Isso significa que corrigir pode não bastar: os dados embutidos no código estão em cada cópia do produto, por isso quem os conheceu uma vez conhece-os em toda a cópia onde não foram mudados.

A diferença entre «corrigir» e «gerir» aparece aqui com a maior clareza. A injeção de comandos fecha-se com uma atualização, as credenciais embutidas fecham-se com atualização, rotação e revogação, e a rotação pode não bastar se a própria conta está embutida no produto. Por isso a organização que corrigiu no dia do anúncio pode estar a salvo da exploração nova, e não a salvo da conta que o atacante conheceu há um ano.

Há outra falha que merece menção porque descreve um estado de conceção e não um erro de programação: «inicialização de um recurso com um valor predefinido inseguro» no serviço de conferências, que permite a um atacante sem autenticação executar conteúdo malicioso preparado de antemão. O produto, com a sua configuração predefinida, aceita o que devia ter recusado. E a configuração predefinida é a que a maioria dos clientes usa, porque não sabe que existe outra.

Os prazos que a agência fixou revelam a ordem do risco: as agências federais devem fechar as falhas da Mitel a 21 de dezembro, três dias depois do anúncio, e as duas da Acronis a 1 de janeiro. A diferença entre prazos assim não é arbitrária: o primeiro é para falhas exploráveis remotamente e sem conta num aparelho na borda, o segundo para falhas que na maioria precisam de privilégio local.

O grupo que pensa estar longe é a organização que considera o servidor de comunicações «um sistema de telefone» e não «um sistema de dados». Um produto deste tipo transporta registos de chamadas, correio de voz, diretórios de empregados e por vezes integrações com o controlo de acesso a edifícios ou com uma plataforma de colaboração. E está na internet porque os empregados ligam-se de fora. Ou seja, pela sua função, um aparelho na borda que transporta dados internos.

A decisão de que o administrador precisa cabe em cinco passos. Primeiro, determinar se o produto é realmente usado e em que versão, porque muitas organizações herdaram servidores de comunicações que a informática não sabe que ainda funcionam. Segundo, corrigir antes do dia 21 onde for possível, e se não for, tirar o aparelho da internet ou restringi-lo, porque três dias não costumam bastar para um ciclo de mudança numa organização grande. Terceiro, procurar o rasto da conta embutida: conferências que ninguém agendou, utilizadores que nenhuma equipa criou e acessos de endereços inesperados. Quarto, rodar todo o segredo que passou pelo aparelho. Quinto, ler o catálogo como sinal sobre o produto e não sobre a falha: oito falhas numa remessa significam que a revisão deve cobrir os quatro componentes e não um.

O lado da Acronis merece uma pausa curta, porque mostra um limite importante do catálogo. O plugin onde estão as duas falhas funciona num ambiente de alojamento partilhado, e as suas falhas elevam privilégios locais. Segundo a atualização do Centro Canadiano de Cibersegurança no mesmo dia, as versões afetadas são anteriores a 1.9.3.1039. O problema é que estes plugins são instalados em servidores onde um fornecedor aloja dezenas de sites, por isso uma falha local num fornecedor significa que um site comprometido pode chegar aos vizinhos.

A lição geral é que o catálogo já não é uma lista de falhas mas um mapa de produtos. Quem o lê entrada por entrada vê dez linhas; quem o lê por produto vê duas mensagens: um servidor de comunicações que se inspeciona com método, e um plugin de cópias de segurança explorado a partir de dentro de ambientes partilhados. Uma boa resposta começa pela segunda, porque reduz o número de linhas que vai ler na próxima remessa.

O que não se sabe: quem explora estas falhas, se foram usadas em ataques com resgate, e quantos aparelhos infetados há na região. O que está estabelecido é que uma grande agência de cibersegurança viu provas de exploração de oito falhas num só produto, que uma delas são credenciais embutidas que uma atualização sozinha não resolve, que o prazo era de três dias, e que muitas organizações ainda não sabem que este servidor faz parte da sua rede.

Mais neste site: as 22 falhas da CISA, a falha Cisco com nota 10 e a fuga da sandbox da ServiceNow.

Também em árabe: النسخة العربية.
