# 🌤️ Chatbot de Clima no Telegram (n8n)

Chatbot no Telegram que informa a temperatura atual e condições climáticas de qualquer cidade do Brasil, usando **n8n** para orquestrar o fluxo e a **API OpenWeatherMap** para consultar os dados.

## 📋 Funcionalidades

- Recebe mensagens de texto no Telegram com o nome de uma cidade
- Normaliza o texto recebido (remove espaços extras e acentuação)
- Consulta a API da OpenWeatherMap para obter dados climáticos atuais
- Responde com temperatura, sensação térmica, umidade e condição do tempo, formatados com emojis
- Trata o caso de cidade não encontrada com uma mensagem de erro amigável

## 🧩 Formato de entrada esperado

O usuário deve enviar a cidade no formato:

```
Cidade,UF,BR
```

Exemplo:
```
São Paulo,SP,BR
```

Se o formato ou nome da cidade estiver incorreto, o bot responde:
```
❌ Cidade não encontrada. Use o formato Cidade,UF,BR (ex.: São Paulo,SP,BR).
```

## 🔧 Fluxo do workflow (n8n)

```
Telegram Trigger
      ↓
Edit Fields (normaliza texto: trim + remove acentos)
      ↓
HTTP Request (consulta OpenWeatherMap)
      ↓
     If (cod == 200?)
    ↙        ↘
 Sucesso     Erro
Edit Fields1  Edit Fields2
    ↓            ↓
Send a text    Send a text
message1       message3
```

## 🚀 Como importar o workflow no n8n

1. Abra seu n8n (self-hosted ou cloud).
2. Vá em **Workflows** → **Import from File** (ou arraste o arquivo `.json` para o canvas).
3. Selecione o arquivo `workflow-telegram-chatbot.json`.
4. O workflow será importado com todos os nodes, mas **sem** as credenciais (elas não são exportadas por segurança — veja abaixo como configurá-las).

## 🔑 Configuração de credenciais

Este workflow depende de **duas credenciais** que precisam ser criadas manualmente no n8n antes de ativar o workflow.

### 1. Credencial do Telegram

1. No node **Telegram Trigger**, clique no campo **Credential** → **Create New Credential**.
2. Peça um token de bot ao [@BotFather](https://t.me/BotFather) no Telegram (`/newbot` ou `/mybots` → seu bot → **API Token**).
3. Cole o token no campo **Access Token**.
4. Salve.
5. Use essa mesma credencial em todos os nodes de envio de mensagem (**Send a text message1** e **Send a text message3**).

### 2. Credencial da OpenWeatherMap (Query Auth)

A chave da API **não fica exposta no workflow** — ela é guardada em uma credencial do tipo **Query Auth**, que injeta o parâmetro `appid` automaticamente nas requisições.

1. Crie uma conta gratuita em [openweathermap.org/api](https://openweathermap.org/api) e gere uma API key em **API keys** no seu perfil.
   > ⚠️ Chaves novas podem levar até 2 horas para ativar.
2. No node **HTTP Request**, vá em **Authentication** → **Generic Credential Type** → **Generic Auth Type** → **Query Auth**.
3. Clique em **Set up credential** (ou no dropdown → **Create New Credential**).
4. Preencha:
   - **Name**: `appid`
   - **Value**: sua API key da OpenWeatherMap
5. Salve e nomeie a credencial (ex.: "OpenWeather API Key").
6. Confirme que a seção **Query Parameters** do HTTP Request **não** tem um parâmetro `appid` manual (ele é adicionado automaticamente pela credencial) — deve conter apenas `q`, `units` e `lang`.

## ⚙️ Parâmetros da requisição HTTP

| Parâmetro | Valor | Descrição |
|---|---|---|
| `q` | `{{ $json.cidade }}` | Cidade no formato `Cidade,UF,BR` |
| `appid` | *(via credencial Query Auth)* | Chave da API OpenWeatherMap |
| `units` | `metric` | Temperatura em Celsius |
| `lang` | `pt_br` | Descrições climáticas em português |

## ▶️ Ativando o workflow

1. Configure as duas credenciais (acima).
2. Teste cada node individualmente com **Execute step** (o workflow deve estar **Inactive** durante os testes, pois o Telegram Trigger não permite modo de teste e modo de produção simultaneamente).
3. Quando tudo estiver funcionando, ative o toggle **Active** no topo do editor.
4. Envie uma mensagem para o bot no Telegram, no formato `Cidade,UF,BR`, e aguarde a resposta.

## ⚠️ Observações de segurança

- Nunca cole a API key ou o token do Telegram diretamente nos parâmetros dos nodes — use sempre o sistema de **Credentials** do n8n.
- Caso qualquer chave seja exposta acidentalmente (print de tela, log, repositório público), revogue-a imediatamente e gere uma nova.
- Se o n8n estiver atrás de um proxy com autenticação (ex.: Cloudflare Access), é necessário liberar (bypass) o caminho `/webhook*` para que o Telegram consiga entregar as mensagens ao webhook.

## 📁 Arquivos

- `workflow-telegram-chatbot.json` — workflow exportado do n8n (sem credenciais)
- `README.md` — este arquivo
