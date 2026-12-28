---
title: "Quatro aplicativos 2FA trojanizados na Microsoft Store escondiam backdoors e infectaram cerca de 220 vítimas"
date: "2026-12-07"
category: "Vulnerabilidades"
slug: "quatro-aplicativos-2fa-trojanizados-na"
summary: "Pesquisadores da Unit 42, da Palo Alto Networks, descobriram que quatro aplicativos trojanizados publicados na Microsoft Store entre setembro e novembro de 2026 escondiam backdoors, segundo o SecurityOnline. Os pesquisadores rastrearam 220 vítimas ativas antes de a Microsoft remover os quatro aplicativos."
cover: "/assets/covers/quatro-aplicativos-2fa-trojanizados-na.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

### Os aplicativos e as duas ondas

Os aplicativos são 2FA Code Engine, Velora Auth, Vespera Auth e Ascalora. Os três primeiros se passavam por ferramentas locais de autenticação em dois fatores, enquanto o Ascalora se passava por uma ferramenta de imagens. A campanha ocorreu em duas ondas: de 22 de setembro a 15 de outubro, um pacote Win32 chamado 2FA Code Engine usava um instalador de terceiros assinado e, após sua remoção, o grupo passou a três aplicativos Electron.

### Como funcionavam

Os aplicativos da segunda onda funcionavam como prometido, mostrando códigos de autenticação reais ou ferramentas de imagens como disfarce, enquanto escondiam código malicioso em uma casca Electron de 182 MB para retardar a análise. As vítimas chegavam por anúncios ou links ao pesquisar «authenticator» e caíam em páginas reais da Store.

Segundo a tabela publicada pelo site, as capacidades incluíam fuga do sandbox pela capacidade runFullTrust, verificações de antivírus, exclusão do Defender para o disco C:, busca de comando e controle pelo Telegram e implantes de reserva.

Minha opinião: uma assinatura da Microsoft em um arquivo não garante que o aplicativo esteja limpo. Se você instalou qualquer um desses quatro, trate o aparelho como comprometido, troque as senhas a partir de um aparelho limpo e não confie em um aplicativo de autenticação de um editor que você não conhece.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
