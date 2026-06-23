# Guia de Configuração: URL de Verificação do Bot Discord

**Data de Criação:** 23 de Junho de 2026

## 1. O que é o Interactions Endpoint URL?

O **Interactions Endpoint URL** é um endpoint HTTPS que você especifica no Discord Developer Portal. Este URL:

- Recebe solicitações de interação do Discord (slash commands, buttons, modals, etc.)
- Valida e responde a essas interações
- Permite que o Discord verifique se seu bot está respondendo corretamente
- É essencial para bots que usam Slash Commands e componentes interativos

## 2. Por Que Configurar um URL de Verificação?

- ✅ Habilita Slash Commands no seu servidor
- ✅ Permite usar buttons, select menus e modals
- ✅ Necessário para componentes interativos avançados
- ✅ Discord valida o endpoint automaticamente
- ✅ Garantir compatibilidade com recursos modernos do Discord

## 3. Requisitos Técnicos

Antes de configurar, você precisa de:

### 3.1 Servidor/Hospedagem

- Um servidor web com suporte a HTTPS (SSL/TLS)
- Acesso a portas HTTPS (geralmente 443)
- Hospedagem confiável (Heroku, AWS, DigitalOcean, etc.)

### 3.2 Linguagem de Programação

Exemplos fornecidos em:
- **JavaScript/Node.js** (discord.js, Eris)
- **Python** (discord.py)
- **Java** (JDA)
- **Go** (discordgo)
- Qualquer linguagem com suporte a HTTPS

### 3.3 Bibliotecas Discord

- discord.js
- discord.py
- JDA (Java Discord API)
- Outras bibliotecas oficiais

## 4. Passo-a-Passo: Configurar URL de Verificação

### 4.1 Acesse o Discord Developer Portal

1. Vá para [Discord Developer Portal](https://discord.com/developers/applications)
2. Faça login com sua conta Discord
3. Clique em sua aplicação/bot
4. Vá para a aba **"General Information"** (Informações Gerais)

### 4.2 Encontre o Interactions Endpoint URL

1. Dentro da aplicação, clique na aba **"General Information"**
2. Role para baixo até encontrar **"Interactions Endpoint URL"**

### 4.3 Configure seu Endpoint

```
https://seu-dominio.com/interactions
```

**Exemplos de URLs válidas:**
```
https://seu-bot.herokuapp.com/interactions
https://api.seu-dominio.com/discord/interactions
https://seu-servidor.com/bot/interactions
https://bot-discord.seu-dominio.com/webhook
```

### 4.4 Validação Automática

Quando você clicar em **"Save"** (Salvar):

1. Discord enviará uma requisição de teste para seu endpoint
2. Seu servidor deve responder corretamente
3. Se falhar, você verá uma mensagem de erro
4. Corrija o erro e tente novamente

---

## 5. Implementar o Endpoint (Exemplos)

### 5.1 Node.js com discord.js

```javascript
const express = require('express');
const { Client, GatewayIntentBits } = require('discord.js');
const nacl = require('tweetnacl');

const app = express();
const client = new Client({ intents: [GatewayIntentBits.Guilds] });

app.use(express.json());

const PUBLIC_KEY = 'SUA_PUBLIC_KEY_AQUI'; // Do Discord Developer Portal

// Middleware de verificação do Discord
function verifyDiscordRequest(req, res, buf, encoding) {
  const signature = req.get('x-signature-ed25519');
  const timestamp = req.get('x-signature-timestamp');

  const isValidRequest = nacl.sign.detached.verify(
    Buffer.from(timestamp + buf.toString('utf8')),
    Buffer.from(signature, 'hex'),
    Buffer.from(PUBLIC_KEY, 'hex')
  );

  if (!isValidRequest) {
    return res.status(401).send('Invalid request signature');
  }
}

app.post('/interactions', express.json({ verify: verifyDiscordRequest }), (req, res) => {
  const interaction = req.body;

  // Responder ao ping de verificação
  if (interaction.type === 1) {
    return res.json({ type: 1 });
  }

  // Responder a comandos (type 2)
  if (interaction.type === 2) {
    res.json({
      type: 4, // CHANNEL_MESSAGE_WITH_SOURCE
      data: {
        content: `Olá ${interaction.member.user.username}! Comando recebido.`
      }
    });
  }

  // Responder a componentes (buttons, etc) (type 3)
  if (interaction.type === 3) {
    res.json({
      type: 4,
      data: {
        content: 'Button clicado!'
      }
    });
  }
});

app.listen(3000, () => {
  console.log('Bot listening on port 3000');
});

client.login('SEU_TOKEN_AQUI');
```

### 5.2 Python com discord.py

```python
from flask import Flask, request, jsonify
from nacl.signing import VerifyKey
from nacl.exceptions import BadSignatureError
import os

app = Flask(__name__)

DISCORD_PUBLIC_KEY = "SUA_PUBLIC_KEY_AQUI"  # Do Discord Developer Portal

@app.route('/interactions', methods=['POST'])
def interactions():
    # Verificar assinatura
    raw_body = request.get_data()
    signature = request.headers.get("X-Signature-Ed25519")
    timestamp = request.headers.get("X-Signature-Timestamp")

    try:
        VerifyKey(bytes.fromhex(DISCORD_PUBLIC_KEY)).verify(
            f'{timestamp}{raw_body.decode()}'.encode(),
            bytes.fromhex(signature)
        )
    except BadSignatureError:
        return jsonify({"error": "Invalid request signature"}), 401

    interaction = request.json

    # Responder ao ping de verificação (type 1)
    if interaction["type"] == 1:
        return jsonify({"type": 1})

    # Responder a comandos (type 2)
    if interaction["type"] == 2:
        return jsonify({
            "type": 4,
            "data": {
                "content": f"Olá {interaction['member']['user']['username']}!"
            }
        })

    # Responder a componentes (type 3)
    if interaction["type"] == 3:
        return jsonify({
            "type": 4,
            "data": {
                "content": "Component interaction received!"
            }
        })

    return jsonify({"error": "Unknown interaction type"}), 400

if __name__ == '__main__':
    app.run(port=3000, debug=False)
```

### 5.3 Obtendo sua Public Key

1. Acesse [Discord Developer Portal](https://discord.com/developers/applications)
2. Selecione sua aplicação
3. Vá para **"General Information"**
4. Role até **"Public Key"** e copie o valor
5. Use este valor nos exemplos acima

---

## 6. Configurar em um Cargo do Servidor

Depois de configurar o URL de verificação, você pode criar um cargo com **Link Verification**:

### 6.1 Passos para Configurar um Cargo com Verificação

1. **Acesse as Configurações do Servidor Discord**
   - Clique em "Server Settings" (Configurações do Servidor)
   - Vá para "Roles" (Cargos)

2. **Crie um Novo Cargo** (se necessário)
   - Clique em "Create Role"
   - Nomeie o cargo (ex: "Verificado")

3. **Configure o Cargo com seu Bot**
   - Use comandos do bot para atribuir automaticamente
   - Configure permissões específicas para o cargo

### 6.2 Exemplo de Comando de Verificação

```javascript
// Comando slash para verificar usuário
client.on('interactionCreate', async interaction => {
  if (!interaction.isChatInputCommand()) return;

  if (interaction.commandName === 'verify') {
    // Verificar se o usuário cumpre requisitos
    const verificationRole = interaction.guild.roles.cache.find(
      role => role.name === 'Verificado'
    );

    await interaction.member.roles.add(verificationRole);
    
    await interaction.reply({
      content: '✅ Você foi verificado!',
      ephemeral: true
    });
  }
});
```

---

## 7. Tipos de Interações que Seu Endpoint Recebe

```
Type 1 - PING
├─ Usado para verificar se seu endpoint está válido
└─ Responda com: { "type": 1 }

Type 2 - APPLICATION_COMMAND
├─ Slash commands executados
└─ Responda com dados de comando

Type 3 - MESSAGE_COMPONENT
├─ Buttons, Select Menus clicados
└─ Responda com dados de componente

Type 4 - APPLICATION_COMMAND_AUTOCOMPLETE
├─ Autocompletar de comandos
└─ Responda com choices

Type 5 - MODAL_SUBMIT
├─ Modal forms submetidos
└─ Responda com dados do modal
```

---

## 8. Troubleshooting: Erros Comuns

### 8.1 "Invalid Request Signature"

**Problema:** Discord não consegue validar seu endpoint

**Solução:**
- ✅ Verifique se está usando a PUBLIC_KEY correta
- ✅ Certifique-se que está validando corretamente
- ✅ Verifique timestamp e signature
- ✅ Use a raw body para validação, não JSON parseado

### 8.2 "Endpoint URL Unreachable"

**Problema:** Discord não consegue acessar seu URL

**Solução:**
- ✅ Certifique-se de usar HTTPS (não HTTP)
- ✅ Verifique se a porta está correta
- ✅ Verifique firewall/configurações de rede
- ✅ Teste o URL em seu navegador ou com curl:
  ```bash
  curl -X POST https://seu-dominio.com/interactions \
    -H "Content-Type: application/json" \
    -d '{"type": 1}'
  ```

### 8.3 "Timeout"

**Problema:** Seu endpoint demora muito para responder

**Solução:**
- ✅ Responda em menos de 3 segundos
- ✅ Processe requisições pesadas em background
- ✅ Use filas (queues) para tarefas longas
- ✅ Otimize seu código

### 8.4 URL Já Está em Uso

**Problema:** Mensagem dizendo que o URL já está registrado

**Solução:**
- ✅ Você pode ter múltiplas aplicações usando o mesmo endpoint
- ✅ Organize as rotas por application_id
- ✅ Ou use diferentes subdomínios para cada bot

---

## 9. Exemplo Completo: Bot com Verificação

### 9.1 Estrutura do Projeto

```
meu-bot/
├── index.js
├── config.json
├── package.json
└── routes/
    └── interactions.js
```

### 9.2 index.js

```javascript
const express = require('express');
const { Client, GatewayIntentBits, REST, Routes } = require('discord.js');
const nacl = require('tweetnacl');
const dotenv = require('dotenv');

dotenv.config();

const app = express();
const client = new Client({ intents: [GatewayIntentBits.Guilds] });

app.use(express.json());

const PUBLIC_KEY = process.env.DISCORD_PUBLIC_KEY;
const TOKEN = process.env.DISCORD_TOKEN;
const CLIENT_ID = process.env.DISCORD_CLIENT_ID;

// Verificar assinatura
function verifyDiscordRequest(req, res, buf, encoding) {
  const signature = req.get('x-signature-ed25519');
  const timestamp = req.get('x-signature-timestamp');

  const isValidRequest = nacl.sign.detached.verify(
    Buffer.from(timestamp + buf.toString('utf8')),
    Buffer.from(signature, 'hex'),
    Buffer.from(PUBLIC_KEY, 'hex')
  );

  if (!isValidRequest) {
    return res.status(401).send('Invalid request signature');
  }
}

// Endpoint de interações
app.post('/interactions', 
  express.json({ verify: verifyDiscordRequest }), 
  (req, res) => {
    const interaction = req.body;

    // PING
    if (interaction.type === 1) {
      return res.json({ type: 1 });
    }

    // COMMAND
    if (interaction.type === 2) {
      const { name } = interaction.data;

      if (name === 'verify') {
        return res.json({
          type: 4,
          data: {
            content: 'Você foi verificado! ✅',
            flags: 64 // ephemeral
          }
        });
      }
    }
  }
);

// Registrar comandos slash
const commands = [
  {
    name: 'verify',
    description: 'Verificar sua conta'
  }
];

const rest = new REST({ version: '10' }).setToken(TOKEN);

(async () => {
  try {
    console.log('Registrando comandos slash...');
    await rest.put(Routes.applicationCommands(CLIENT_ID), { body: commands });
    console.log('✅ Comandos registrados!');
  } catch (error) {
    console.error('Erro ao registrar comandos:', error);
  }
})();

// Iniciar bot
client.on('ready', () => {
  console.log(`✅ Bot logado como ${client.user.tag}`);
});

client.login(TOKEN);

// Iniciar servidor
app.listen(3000, () => {
  console.log('🚀 Servidor de interações rodando na porta 3000');
  console.log('Endpoint: https://seu-dominio.com/interactions');
});
```

---

## 10. Hospedagem Recomendada

| Serviço | Preço | HTTPS | Recomendação |
|---------|-------|-------|--------------|
| Heroku | Gratuito/Pago | ✅ | Ótimo para iniciantes |
| AWS | Pago | ✅ | Escalável |
| DigitalOcean | $4+/mês | ✅ | Bom custo-benefício |
| Railway | Gratuito/Pago | ✅ | Alternativa ao Heroku |
| Replit | Gratuito | ✅ | Rápido para testes |
| Google Cloud | Gratuito/Pago | ✅ | Muito confiável |

---

## 11. Links Úteis

- 📚 [Documentação Discord Interactions](https://discord.com/developers/docs/interactions/receiving-and-responding)
- 🔑 [Discord Developer Portal](https://discord.com/developers/applications)
- 📖 [discord.js Dokumentação](https://discord.js.org/)
- 🐍 [discord.py Dokumentação](https://discordpy.readthedocs.io/)

---

## 12. Dúvidas Frequentes

### P: É obrigatório usar Interactions Endpoint URL?

**R:** Não é obrigatório, mas é altamente recomendado. Sem ele, você pode usar apenas intents de gateway. Com ele, ganha acesso a Slash Commands e componentes interativos.

### P: Posso mudar o URL depois?

**R:** Sim! Acesse as configurações e atualize o URL. Discord verificará o novo endpoint.

### P: Qual é o limite de requisições?

**R:** Discord tem rate limits gerais de API, mas interações não têm limite específico. Responda em menos de 3 segundos.

### P: Preciso de um domínio próprio?

**R:** Se for um bot pequeno, pode usar subdomínios gratuitos. Para produção, recomenda-se um domínio próprio.

---

## 13. Contato e Suporte

Para dúvidas sobre configuração:

- **Discord:** 2hiu
- **Email:** clarappyetra8@gmail.com
- **Repositório:** https://github.com/woiiwoo/discord-bot-terms

---

**Última atualização:** 23 de Junho de 2026

**Versão:** 1.0

**Status:** ✅ Pronto para uso em produção
