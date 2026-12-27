[🇧🇷 Português](README.pt-br.md) | [🇺🇸 English](README.md)

# Discord Welcome Bot 🤖

Um bot para Discord desenvolvido em Python, com o objetivo de automatizar as boas-vindas de novos membros em um servidor.

## 🎯 Objetivo

O projeto foi desenvolvido para facilitar a recepção de novos integrantes de um servidor Discord, enviando automaticamente uma mensagem de boas-vindas com orientações e links para os principais canais.

## ⚙️ Funcionalidades

- Detecta automaticamente quando um novo membro entra no servidor.
- Envia uma mensagem de boas-vindas no canal configurado.
- Menciona o novo integrante.
- Apresenta o canal de regras do servidor.
- Indica o canal de bate-papo.
- Informa onde serão publicados os alertas de transmissões ao vivo.

## 🛠️ Tecnologias utilizadas

- Python
- Discord.py
- Discord API

## 📚 Conceitos aplicados

- Programação orientada a eventos.
- Funções assíncronas (`async` e `await`).
- Eventos do Discord (`on_ready` e `on_member_join`).
- Intents e permissões.
- Integração com API.

## 🚀 Como executar

### 1. Clone o repositório

```bash
git clone URL_DO_REPOSITORIO
```

### 2. Acesse a pasta do projeto

```bash
cd NOME_DO_REPOSITORIO
```

### 3. Instale a biblioteca necessária

```bash
pip install discord.py
```

### 4. Configure o bot

- Crie uma aplicação no [Discord Developer Portal](https://discord.com/developers/applications).
- Adicione um bot à aplicação.
- Ative o **Server Members Intent** nas configurações de Bot.
- Configure as permissões necessárias para visualizar canais, enviar mensagens e mencionar membros.
- Configure os IDs dos canais utilizados pelo código.

### 5. Configure o token

Adicione o token do seu bot à configuração de execução.

**Importante:** nunca publique seu token diretamente no código ou no GitHub. Utilize uma variável de ambiente para armazená-lo com segurança.

### 6. Execute o projeto

```bash
python welcome.py
```

## 📌 Status

Projeto funcional em sua proposta inicial, desenvolvido como parte dos meus estudos em Python e integração com APIs.

## 🎓 Aprendizados

Este projeto foi uma oportunidade de praticar Python em uma aplicação real, explorando eventos, programação assíncrona e integração com a API do Discord.
