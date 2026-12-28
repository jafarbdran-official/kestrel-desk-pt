---
title: "Microsoft alerta para uma falha zero-day no Exchange Server explorada via Outlook Web Access"
date: "2026-12-14"
category: "Vulnerabilidades"
slug: "microsoft-alerta-para-uma-falha-zero-day-no-exchange"
summary: "No domingo a Microsoft divulgou mitigações para uma falha crítica de dia zero no Exchange Server que está sendo explorada em ataques contra usuários do Outlook Web Access (OWA), segundo o BleepingComputer."
cover: "/assets/covers/microsoft-alerta-para-uma-falha-zero-day-no-exchange.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

A vulnerabilidade de falsificação é registrada como CVE-2026-145693 e afeta o Exchange Server Subscription Edition (SE). Versões anteriores como Exchange 2016 e 2019 também são vulneráveis, mas estão fora de suporte e não receberão correção de segurança.

A Microsoft diz que um atacante pode explorá-la enviando um e-mail especialmente construído. Se o usuário abrir no Outlook Web Access e certas condições de interação forem cumpridas, JavaScript arbitrário roda no contexto do navegador. A empresa afirma que a exploração foi detectada.

A Microsoft ainda não publicou atualização de segurança, mas diz que o Serviço de Mitigação de Emergência do Exchange (EEMS) aplicará a mitigação automaticamente nos servidores Exchange SE. O serviço roda em servidores de caixa de correio e é habilitado automaticamente nos servidores com essa função. Administradores que não possam usá-lo, ou que operem ambientes isolados da rede, podem baixar a versão mais recente da Ferramenta de Mitigação Local do Exchange (EOMT) e executar o script num console de gerenciamento do Exchange com privilégios elevados.

A empresa destaca que se trata de mitigação de emergência e não de atualização permanente, e que ela não protege sessões OWA abertas no Internet Explorer nem no Edge em modo Internet Explorer, porque eles não suportam a Política de Segurança de Conteúdo (CSP) na qual a proteção se baseia.

A aplicação causa problemas. A função de imprimir calendário do OWA pode não funcionar, imagens embutidas podem não aparecer corretamente no painel de leitura, o conjunto de integridade OWACalendar.Proxy pode aparecer como não saudável e disparar alertas em ferramentas de monitoramento, e calendários publicados podem falhar com erro 500. A Microsoft recomenda ignorar esses alertas até a correção ser publicada.

A mitigação é a mesma usada para CVE-2026-42897, outra falha do tipo XSS explorada como dia zero e corrigida em junho. A Shadowserver acompanha quase 5 mil servidores Exchange expostos à internet e vulneráveis a ataques contra essa falha, a maioria na Europa (2.148) e na América do Norte (1.553). Nos últimos cinco anos a CISA marcou 20 vulnerabilidades do Exchange como exploradas ativamente, e 14 delas foram usadas por grupos de ransomware.

A correção definitiva ainda não saiu, então a mitigação de emergência é a única linha de defesa. Quem opera Exchange em servidores próprios deve confirmar que o EEMS está ativo ou aplicar o EOMT hoje, e sair das versões sem suporte onde for possível, porque elas seguirão sem correção.

Tradução automática do original; não revisada por um editor humano. A edição em árabe é a versão de referência.
