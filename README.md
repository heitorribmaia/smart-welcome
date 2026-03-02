# 🌸 Dia da Mulher — Disparo Automático de Mensagens no WhatsApp

Workflow em n8n para envio automático de mensagens de boas-vindas no WhatsApp em campanhas sazonais, com controle de duplicidade via Google Sheets.

---

## 📋 Sobre o Projeto

O **Dia da Mulher** é um workflow de disparo automático desenvolvido no n8n para a **Alexia Engels Flores**. Ele garante que cada cliente receba a mensagem de boas-vindas apenas uma vez, mesmo que entre em contato múltiplas vezes durante a campanha.

---

## ✨ Funcionalidades

- 📨 **Disparo automático de mensagem** de boas-vindas ao primeiro contato do cliente
- 🔁 **Controle de duplicidade** — o cliente só recebe a mensagem uma vez
- 👤 **Detecção de mensagem do vendedor** — quando é o próprio vendedor que inicia, registra como "enviado" sem disparar novamente
- 📋 **Registro automático de clientes** no Google Sheets
- ⏱️ **Delay de 3 segundos** antes de verificar o status (evita condição de corrida)
- 🔗 **Integração com Evolution API** para envio via WhatsApp

---

## 🛠️ Tecnologias e Integrações

| Ferramenta | Uso |
|---|---|
| [n8n](https://n8n.io) | Plataforma de automação |
| [Evolution API](https://evolution-api.com) | Envio de mensagens no WhatsApp |
| Google Sheets | Controle de clientes e status de envio |

---

## 🔄 Como o Workflow Funciona

```
Webhook (nova mensagem recebida)
  └── É mensagem do vendedor?
        ├── SIM → Marca como "enviado" no Sheets (sem disparar mensagem)
        └── NÃO → Adiciona número no Sheets
                    └── Aguarda 3s
                          └── Verifica status no Sheets
                                └── Já foi enviado?
                                      ├── SIM → Não faz nada
                                      └── NÃO → Envia mensagem de boas-vindas
                                                  └── Atualiza status para "enviado"
```

---

## 🚀 Como Usar

### Pré-requisitos

- n8n instalado (self-hosted ou cloud)
- Evolution API configurada e conectada ao WhatsApp
- Google Sheets com as colunas `Número` e `Status`
- Credencial de Google Service Account configurada no n8n

### Importando o Workflow

1. Acesse seu n8n
2. Vá em **Workflows → Import from file**
3. Selecione o arquivo `DIA_DA_MULHER.json`
4. Atualize a credencial do Google Sheets nos nós que utilizam Google Sheets
5. Aponte o ID da planilha para a sua própria planilha
6. Ative o webhook e o workflow

### Estrutura da Planilha Google Sheets

| Número | Status |
|---|---|
| 5511999999999@s.whatsapp.net | enviado |

---

## ⚠️ Observações

- Este workflow foi criado para uma campanha específica (Dia da Mulher) mas pode ser adaptado para qualquer campanha sazonal
- Substitua o ID da planilha do Google Sheets pela sua própria antes de usar
- A mensagem de boas-vindas pode ser editada diretamente no nó **MENSAGEM**

---

## 📄 Licença

Projeto de uso interno. Todos os direitos reservados.
