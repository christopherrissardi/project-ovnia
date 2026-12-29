<div align="center">

# Project Ovnia

**Bot experimental para Discord com IA, construído com `discord.py` e `g4f` para prompts conversacionais e assistência automatizada em servidores.**

[![Language: Python](https://img.shields.io/badge/Language-Python%203.12-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![Framework: discord.py](https://img.shields.io/badge/Framework-discord.py-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordpy.readthedocs.io/)
[![Status: Experiment](https://img.shields.io/badge/Status-Experiment-orange?style=for-the-badge)](#contexto-experimental-e-limitações)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue?style=for-the-badge)](LICENSE)

[English](README.md) • **Português (BR)**

[Visão Geral](#-visão-geral) • [Contexto Experimental e Limitações](#-contexto-experimental-e-limitações) • [Funcionalidades](#-funcionalidades) • [Comandos](#-comandos) • [Instalação](#-instalação-e-uso) • [Licença](#-licença)

</div>

---

## 📖 Visão Geral

O **Project Ovnia** é um bot experimental para Discord criado em 2024 para trazer IA conversacional diretamente para servidores usando `discord.py` e `g4f` (`gpt4free`) com suporte a `nest_asyncio`. Ele expõe comandos simples com prefixo (`!!!`) para consultar modelos de linguagem e exibir informações do bot.

> **Nota:** Este repositório foi criado como um **experimento e exercício de aprendizado**, não como um projeto pronto para produção.

---

## ⚠️ Contexto Experimental e Limitações

A ideia original por trás deste repositório era integrar uma **IA totalmente gratuita e de um bom modelo** em um bot do Discord sem depender de APIs pagas. Como o `g4f` (`gpt4free`) é escrito em Python, sua biblioteca foi importada diretamente no código Python do bot para que tudo funcionasse corretamente. Porém, em 2024, não existia uma forma 100% gratuita e nativa de acessar modelos de alta qualidade — as APIs confiáveis eram pagas e os modelos disponíveis gratuitamente eram todos de baixa qualidade.

A única alternativa na época para usar um bom modelo de forma gratuita era por meio do módulo do Gemini no repositório `g4f` (`gpt4free`), que **funcionava exclusivamente com cookies do navegador**. Para que funcionasse, era necessário extrair os cookies do site do Gemini e inseri-los no bot.

Isso gerava um **grande problema de segurança**:
- Todo e qualquer input de qualquer usuário em um servidor que utilizasse a IA do bot era enviado diretamente para a **conta do Gemini** da qual os cookies foram extraídos.
- Do **ponto de vista de desenvolvimento**, era possível fazer funcionar.
- Do **ponto de vista de segurança**, era **completamente inviável**.

Embora hoje existam opções viáveis e gratuitas, em 2024 definitivamente não existiam. Por isso, este repositório permanece como um registro de **aprendizado** devido às limitações técnicas e de segurança enfrentadas na época.

---

## ✨ Funcionalidades

| Funcionalidade | Descrição |
| :--- | :--- |
| **🧠 Integração com IA** | Conecta ao `g4f.client.Client` para responder perguntas diretamente nos canais do Discord |
| **⚡ Suporte a Event Loop Assíncrono** | Usa `nest_asyncio` para executar chamadas assíncronas aninhadas da IA dentro do `discord.py` |
| **🍪 Configuração de Cookies** | Suporta cookies de provedor configuráveis (`set_cookies`), exigidos pelo backend do Gemini na época |
| **💬 Prefixo Customizado (`!!!`)** | Prefixo dedicado para evitar conflitos com outros bots do servidor |

---

## 📂 Estrutura do Projeto

```text
project-ovnia/
├── main.py          # Inicialização do bot, configuração de cookies e comandos do Discord
├── LICENSE          # Licença MIT
├── README.md        # Documentação do projeto (Inglês)
└── README.pt-BR.md  # Documentação do projeto (Português)
```

---

## 💬 Comandos

| Comando | Descrição |
| :--- | :--- |
| `!!!projectovnia` | Exibe informações do projeto e visão geral do bot |
| `!!!ia` | Mostra instruções de uso do assistente de IA |
| `!!!gpt4 <pergunta>` | Envia um prompt para o provedor GPT-4 |
| `!!!ovnia <pergunta>` | Consulta o assistente de IA Ovnia |

---

## 🚀 Instalação e Uso

### 1. Clone o repositório
```bash
git clone https://github.com/christopherrissardi/project-ovnia.git
cd project-ovnia
```

### 2. Instale as dependências
```bash
pip install discord.py g4f nest_asyncio
```

### 3. Configure o token do bot
Defina o token do bot do Discord e quaisquer cookies opcionais de provedor em `main.py` (ou via variáveis de ambiente) antes de executar.

> **Aviso de Segurança:** Não utilize cookies pessoais do navegador em servidores compartilhados ou públicos do Discord. Todos os inputs dos usuários serão associados à conta vinculada a esses cookies.

### 4. Inicie o bot
```bash
python main.py
```

---

## 📄 Licença

Este projeto está licenciado sob a **Licença MIT** — veja o arquivo [LICENSE](LICENSE) para mais detalhes.

<div align="center">

Feito com ☕ por [**Christopher Rissardi**](https://github.com/christopherrissardi)

</div>
