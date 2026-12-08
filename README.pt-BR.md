# Protótipo de Automação de Mensagens pelo WhatsApp

[🇺🇸 English](README.md) | [🇧🇷 Português](README.pt-BR.md)

Protótipo desktop legado em Python que armazena contatos localmente e prepara mensagens personalizadas pelo fluxo do WhatsApp Web no navegador.

## Funcionalidades identificadas no código

- Formulário Tkinter para inserir nome e telefone de um contato
- Banco SQLite para registros locais de contatos
- Utiliza PyWhatKit para iniciar a composição de mensagens no WhatsApp Web
- Utiliza automação de teclado para fechar a aba do navegador após o fluxo de envio

## Tecnologias

- Python 3.9+
- Tkinter e SQLite (biblioteca padrão do Python)
- PyWhatKit
- keyboard

## Dependências

```bash
python -m pip install pywhatkit keyboard
```

## Privacidade e envio responsável

Este é um protótipo legado, não uma integração oficial com a API do WhatsApp. Utilize somente com contatos que tenham autorizado explicitamente o recebimento de mensagens. Respeite as regras aplicáveis de mensagens, evite envios não solicitados/em massa e proteja o banco SQLite local de contatos. Não envie registros reais de contatos para o Git.

## Status

O código exige que o WhatsApp Web esteja aberto no navegador e depende de automação da interface. Não foi verificado em relação ao comportamento atual do WhatsApp e não está pronto para produção.

## Licença

O repositório ainda não documenta uma licença específica.
