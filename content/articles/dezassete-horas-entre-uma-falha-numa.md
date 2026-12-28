---
title: "Dezassete horas entre uma falha numa ferramenta de compilação e as bases de dados de clientes: o que aconteceu na ScyllaDB Cloud"
date: "2026-12-24"
category: "Segurança corporativa"
slug: "dezassete-horas-entre-uma-falha-numa"
summary: "Entre 16 e 19 de dezembro de 2026, um atacante entrou nos ambientes de desenvolvimento, integração contínua e produção da plataforma ScyllaDB Cloud, chegou às palavras-passe de bases de dados de clientes ali guardadas e leu dados de várias delas. O balanço publicado: onze clientes afetados, exfiltração observada num conjunto pequeno de clusters e nenhuma prova de alteração dos dados."
cover: "/assets/covers/dezassete-horas-entre-uma-falha-numa.webp"
tags: ["Tecnologia", "Segurança corporativa"]
---

A entrada não foi uma falha na base de dados mas num serviço interno de monitorização. Segundo a NebuSec, a empresa que investigou, o atacante explorou uma vulnerabilidade de falsificação de pedidos do lado do servidor (SSRF) num ponto exposto à internet de um serviço de monitorização de compilações, obteve com ela um token de administrador do Jenkins e desse token extraiu todas as credenciais ali guardadas.

Antes tinha tentado o caminho mais fácil: tentativas de acesso a serviços de terceiros usados pela empresa, como o CRM, a plataforma de suporte e o fornecedor de autenticação única. Falharam, o que empurrou a intrusão para o serviço interno, o tipo de componente que costuma ser menos vigiado por se presumir que está dentro.

A partir do token do Jenkins o atacante moveu-se lateralmente, clonou repositórios privados do GitHub e chegou ao plano de controlo de produção em 17 horas. Ali estavam as palavras-passe das bases de dados dos clusters de clientes, a chave que abre os dados.

Como os clusters da ScyllaDB só aceitam ligações de endereços aprovados, a leitura não era imediata. O atacante acrescentou regras de firewall que admitiam apenas os seus servidores, cluster a cluster. O controlo funcionou exatamente como foi desenhado; o atacante estava dentro do desenho.

O incidente foi descoberto a 18 de dezembro, quando a empresa notou as novas regras na conta cloud de um cliente. Desativou a chave de produção usada, bloqueou os endereços e retirou os acessos, as regras e as credenciais tiradas do Jenkins.

A 19 de dezembro o atacante voltou, com credenciais que tinham sido retiradas do Jenkins mas nunca revogadas noutro lugar. Esse detalhe é a lição mais importante: retirar uma credencial do sistema de onde foi roubada não é revogá-la. A ScyllaDB fez uma segunda ronda de contenção e rodou segredos do plano de controlo, de serviços, palavras-passe SSH, credenciais de utilizadores da plataforma, de bases de dados, de CRM e suporte, e as máquinas virtuais dos nós.

A 20 de dezembro voltou a colocar uma versão corrigida do anfitrião de monitorização, já sem exposição à internet, e afirmou que só a Scylla Cloud foi afetada e que nenhum ficheiro de lançamento foi alterado. A 21 de dezembro a NebuSec confirmou que o utilizador IAM de porta dos fundos criado pelo atacante foi neutralizado, com a única chave inativa e políticas de recusa total.

O que foi alcançado vai muito além dos dados de clientes: credenciais, código-fonte privado, palavras-passe e segredos de clientes, chaves de produção, ficheiros de estado do Terraform, dados de negócio e tokens de integração contínua. Essa colheita significa que o incidente não termina a rodar uma palavra-passe, mas a rever tudo o que esse token podia tocar.

A segunda lição é que interno não é uma propriedade de segurança. O serviço de monitorização nunca foi pensado para o público, mas um dos seus pontos era acessível, e bastou. A maioria das grandes intrusões dos últimos anos não começou na porta que todos vigiam, mas numa ferramenta pequena instalada para vigiar outra coisa.

A terceira lição diz respeito aos clientes. O conselho da empresa foi concreto: rodar as credenciais de todas as bases de dados, rever como foram usadas desde 16 de dezembro, remover endereços IP desconhecidos das listas de permitidos e apagar qualquer permissão, papel ou utilizador que o cliente não tenha criado.

O caso deixa uma pergunta melhor do que saber se um fornecedor foi comprometido: até onde podia ir a falha. Um fornecedor de bases de dados na nuvem não guarda registos civis nem números de cartão, mas guarda o que abre os dados dos seus clientes: palavras-passe, chaves e ficheiros de estado. Esse é o preço real de qualquer plataforma gerida por outro.
