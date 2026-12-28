---
title: "Campanha DevGating no PyPI usa as dependências Python da vítima como chave de descriptografia"
date: "2026-12-08"
category: "Vulnerabilidades"
slug: "devgating-pypi-campaign"
summary: "Os pesquisadores da Island Aidan Rivevo e Ofek Ronen documentaram uma campanha ativa no repositório Python PyPI, chamada DevGating, que opera desde 25 de setembro de 2026 em quatro ondas e oito pacotes."
cover: "/assets/covers/devgating-pypi-campaign.webp"
tags: ["Tecnologia", "Vulnerabilidades"]
---

O malware obtém a chave de descriptografia do nome de um módulo carregado com a biblioteca Requests no ambiente da vítima e divide a carga em dois pacotes de contas diferentes, de modo que examinar um só não revela nada. O pacote de fachada, mailreader, oferece um analisador de e-mail que funciona.

Depois de descriptografar, um arquivo pth garante a persistência, e o código Python é executado a partir da memória no Linux e baixado de um site de ponto final. Uma onda anterior havia distribuído uma ferramenta de controle remoto.

Tradução automática do original em árabe; não revisada por um editor humano. A edição em árabe é a versão de referência.
