<div align="center">

# Supernova/baileys

**v1.3.5** · Fork do Baileys com suporte a todos os tipos de mensagens, chamadas de voz/vídeo e reforço de segurança no transporte e mídia

> v1.3.5: validação completa do certificado Noise, downloads de mídia com MAC e DNS seguros, isolamento de handlers e proteção do auth state. Veja o [Changelog](#changelog).

[![NPM](https://img.shields.io/npm/v/supernova-baileys?color=7c3aed&style=flat-square&label=npm)](https://www.npmjs.com/package/supernova-baileys)
[![GitHub](https://img.shields.io/badge/github-Dcsc2011%2FSupernova--Baileys-7c3aed?style=flat-square&logo=github)](https://github.com/Dcsc2011/Supernova-Baileys)
[![License](https://img.shields.io/badge/license-MIT-6366f1?style=flat-square)](LICENSE)
[![Author](https://img.shields.io/badge/by-itz__d4m0cl3s-ec4899?style=flat-square)](https://www.instagram.com/itz_d4m0cl3s/)
[![Instagram](https://img.shields.io/badge/instagram-@itz__d4m0cl3s-e1306c?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/itz_d4m0cl3s/)
[![Node](https://img.shields.io/badge/node-%3E%3D20-7c3aed?style=flat-square)](https://nodejs.org)

</div>

---

## Instalação

Pelo NPM (recomendado):

```bash
npm i supernova-baileys
```

Ou usando Yarn / Pnpm:
```bash
yarn add supernova-baileys
# ou
pnpm add supernova-baileys
```

Também é possível instalar direto do GitHub:
```bash
npm i github:Dcsc2011/Supernova-Baileys
```

No código:
```javascript
import makeWASocket from 'supernova-baileys'
// ou CommonJS:
const { default: makeWASocket } = require('supernova-baileys')
```

Dependências opcionais (só se for usar o recurso específico):
```bash
npm i sharp          # sticker pack a partir de imagem que não é webp (jimp não codifica webp)
npm i fluent-ffmpeg  # só para quem usa o MessageBuilder avançado (lib/MB.cjs)
```

Requer `ffmpeg` instalado no sistema (com suporte a `libopus`) para conversão automática de áudio PTT. Confirme com `ffmpeg -encoders | grep opus`.

---

## Índice

1. [Conexão](#1-conexão)
2. [Mensagens de mídia](#2-mensagens-de-mídia)
3. [Mensagens especiais](#3-mensagens-especiais)
4. [Botões e interativos](#4-botões-e-interativos)
5. [Sticker Pack nativo](#5-sticker-pack-nativo)
6. [Canais Newsletter](#6-canais-newsletter)
7. [Enquetes com decrypt](#7-enquetes-com-decrypt)
8. [AI Rich](#8-ai-rich)
9. [LID / JID — Sistema avançado](#9-lid--jid--sistema-avançado)
10. [Username (@usuario)](#10-username-usuario)
11. [MessageBuilder — Button, ButtonV2, Carousel, AIRich](#11-messagebuilder--button-buttonv2-carousel-airich)
12. [Botões estendidos](#12-botões-estendidos)
13. [Grupos](#13-grupos)
14. [Perfil e privacidade](#14-perfil-e-privacidade)
15. [Eventos do socket](#15-eventos-do-socket)
16. [Utilitários](#16-utilitários)
17. [Fixar / Desfixar mensagens](#17-fixar--desfixar-mensagens)
18. [Resolução de nomes (getName)](#18-resolução-de-nomes-getname)
19. [PTT real com qualquer formato](#19-ptt-real-com-qualquer-formato)
20. [Guard de pagamento stealth](#20-guard-de-pagamento-stealth-anti-fraude)
21. [Bad MAC Handler](#21-bad-mac-handler--sessões-signal)
22. [Resolução LID → telefone via grupo](#22-resolução-lid--telefone-via-grupo)
23. [Versão do WhatsApp sempre atualizada](#23-versão-do-whatsapp-sempre-atualizada)
24. [WhatsApp Flows — Formulários](#24-whatsapp-flows--formulários-interativos)
25. [Mensagens agendadas](#25-mensagens-agendadas)
26. [Status em grupo (GroupStatusMessageV2)](#26-status-em-grupo-groupstatusmessagev2)
27. [Figurinha de Avatar (isAvatar)](#27-figurinha-de-avatar-isavatar)
28. [Álbum (múltiplas mídias agrupadas)](#28-álbum-múltiplas-mídias-agrupadas)
29. [Chamadas de voz e vídeo (calls)](#29-chamadas-de-voz-e-vídeo-calls)
30. [Visualização única, status e envelopes atuais](#30-visualização-única-status-e-envelopes-atuais)

---

## 1. Conexão

### Básico

```js
const {
    default: makeWASocket,
    useMultiFileAuthState,
    DisconnectReason,
    Browsers,
    getBestWaVersion
} = require('supernova-baileys')

const { state, saveCreds } = await useMultiFileAuthState('./session')
const { version, isLatest, source } = await getBestWaVersion()

const sock = makeWASocket({
    version,
    auth:    state,
    browser: Browsers.ubuntu('Chrome'),
    printQRInTerminal: false,
    logger:  require('pino')({ level: 'silent' }),
    getMessage: async (key) => {
        const msg = await store.loadMessage(key.remoteJid, key.id)
        return msg?.message || undefined
    }
})

sock.ev.on('creds.update', saveCreds)
```

> Use `getBestWaVersion()` em vez de `fetchLatestWaWebVersion()` — ela tenta as duas fontes e só aceita resultado se buscou fresco de verdade, sem cair silenciosamente num fallback desatualizado que pode causar erros 403.

### Opções recomendadas para produção

```js
const sock = makeWASocket({
    version,
    auth:    state,
    browser: Browsers.ubuntu('Chrome'),
    printQRInTerminal: false,
    logger:  require('pino')({ level: 'silent' }),
    connectTimeoutMs:        60000,
    defaultQueryTimeoutMs:   60000,
    keepAliveIntervalMs:     25000,   // ping periódico pra manter o socket vivo
    syncFullHistory:         false,   // não baixa histórico inteiro (mais leve e rápido)
    shouldSyncHistoryMessage: () => false,
    generateHighQualityLinkPreview: false,
    emitOwnEvents:           false,   // não reprocessa mensagens do próprio bot
    getMessage: async (key) => {
        // IMPORTANTE: retorne msg.message (WAMessage), não o WebMessageInfo inteiro —
        // retornar o objeto completo causa falha silenciosa no processamento de eventos
        const msg = await store.loadMessage(key.remoteJid, key.id)
        return msg?.message || undefined
    }
})
```

### Reconexão robusta (com anti-ban do 405)

O tratamento correto de cada motivo de desconexão é o que evita loops de reconexão e, principalmente, **ban por rate limit** (405). Reconectar rápido demais ao receber 405 é o principal precursor de ban.

```js
sock.ev.on('connection.update', async (update) => {
    const { connection, lastDisconnect } = update

    if (connection === 'open') {
        console.log('Conectado ✔')
        return
    }

    if (connection === 'close') {
        const code = lastDisconnect?.error?.output?.statusCode

        if (code === DisconnectReason.loggedOut) {
            // sessão encerrada de vez — apague a pasta session e re-pareie
            console.log('Deslogado. Apague a sessão e re-pareie.')
            process.exit()

        } else if (code === DisconnectReason.forbidden || code === 403) {
            // conta revogada pelo WhatsApp
            console.log('Sessão revogada (403). Apague a sessão e re-pareie.')
            process.exit()

        } else if (code === DisconnectReason.connectionReplaced) {
            // outra sessão abriu no mesmo número — encerre pra não entrar em loop
            console.log('Conflito: outra sessão ativa no mesmo número.')
            process.exit()

        } else if (code === 405) {
            // ANTI-BAN: 405 = rate limit. Reconectar rápido leva a BAN.
            // Espere bastante (60s) antes de tentar de novo.
            console.log('[ANTI-BAN] 405 (rate limit). Aguardando 60s...')
            await new Promise(r => setTimeout(r, 60000))
            startBot()

        } else if (code === DisconnectReason.restartRequired) {
            // 515 é normal logo após o pareamento — reconecta imediato
            startBot()

        } else {
            // qualquer outro motivo (conexão perdida, timeout) — espera 5s
            console.log(`Reconectando (motivo ${code})...`)
            await new Promise(r => setTimeout(r, 5000))
            startBot()
        }
    }
})
```

### Watchdog — detecta socket "zumbi"

Às vezes o socket para de receber mensagens mas o `connection.update` não dispara `close` (fica num estado morto silencioso). Um watchdog checa o `readyState` do WebSocket e reinicia se necessário:

```js
let lastMsgTime = Date.now()
sock.ev.on('messages.upsert', () => { lastMsgTime = Date.now() })

const watchdog = setInterval(async () => {
    const inativoSeg = Math.floor((Date.now() - lastMsgTime) / 1000)
    if (inativoSeg < 600) return // menos de 10 min sem msg — ok

    // 1 = OPEN. Qualquer outro estado = socket morto
    if (sock.ws?.readyState !== 1) {
        console.log('[WATCHDOG] Socket morto. Reiniciando...')
        clearInterval(watchdog)
        startBot()
        return
    }

    // socket diz que está aberto — confirma com um ping real
    try {
        await sock.sendPresenceUpdate('available')
        lastMsgTime = Date.now()
    } catch {
        console.log('[WATCHDOG] Ping falhou. Reiniciando...')
        clearInterval(watchdog)
        startBot()
    }
}, 120000) // checa a cada 2 min
```

### Pairing Code

```js
const code = await sock.requestPairingCode('5511999999999')
const code = await sock.requestPairingCode('5511999999999', 'MYBOT001') // personalizado — 8 chars
```

> Peça o pairing code alguns segundos após criar o socket (ex: dentro de um `setTimeout` de 3s), e só quando `!sock.authState.creds.registered`.

### Store em memória

```js
const store = {
    messages: {},
    bind: (ev) => {
        ev.on('messages.upsert', ({ messages }) => {
            for (const msg of messages) {
                if (!msg.key?.remoteJid) continue
                store.messages[msg.key.remoteJid] ??= {}
                store.messages[msg.key.remoteJid][msg.key.id] = msg
            }
        })
    },
    loadMessage: async (jid, id) => store.messages[jid]?.[id] || null
}
store.bind(sock.ev)
```

---

## Envio de mensagens privadas

Para responder a uma conversa privada, use o JID original da mensagem recebida ou o JID de telefone confirmado pelo WhatsApp:

```js
// Responder no mesmo chat: preserve o JID recebido (pode ser @s.whatsapp.net ou @lid)
const jid = message.key.remoteJid
await sock.sendMessage(jid, { text: 'Olá! Mensagem enviada.' }, { quoted: message })
```

Para iniciar uma conversa usando um número, passe o número internacional sem o sinal `+` e o sufixo `@s.whatsapp.net`:

```js
await sock.sendMessage('258XXXXXXXXX@s.whatsapp.net', { text: 'Olá!' })
```

**Importante:** não transforme manualmente um JID `@lid` num JID `@s.whatsapp.net` inventando o número. Preserve o JID recebido; a biblioteca usa o mapeamento LID/PN e valida as sessões Signal necessárias antes de cifrar a mensagem.

Se usar um armazenamento de autenticação próprio, persista também todas as alterações em `authState.keys` (incluindo `keys.set()`), não apenas `creds.update`. O estado Signal atualizado é necessário para que as mensagens cifradas continuem a chegar ao destinatário. `useMultiFileAuthState` já trata dessa persistência.

---

## 2. Mensagens de mídia

Todos os campos de mídia aceitam `Buffer`, `{ url: 'https://...' }` ou `{ stream }`.

```js
await sock.sendMessage(jid, { text: 'Olá!' })
await sock.sendMessage(jid, { text: '@5511...!', mentions: ['5511999999999@s.whatsapp.net'] })
await sock.sendMessage(jid, { image: { url: 'https://...' }, caption: 'Legenda' })
await sock.sendMessage(jid, { video: buffer, caption: 'Legenda', gifPlayback: false })
await sock.sendMessage(jid, { audio: buffer, mimetype: 'audio/mpeg', ptt: false })
await sock.sendMessage(jid, { audio: buffer, ptt: true }) // PTT — converte automaticamente
await sock.sendMessage(jid, { document: buffer, mimetype: 'application/pdf', fileName: 'doc.pdf' })
await sock.sendMessage(jid, { sticker: buffer })
await sock.sendMessage(jid, {
    album: [{ image: buffer1 }, { image: buffer2 }, { video: bufferVideo }]
}) // veja a seção 28 para o guia completo de álbum
await sock.sendMessage(jid, {
    contacts: {
        displayName: 'João',
        contacts: [{ vcard: 'BEGIN:VCARD\nVERSION:3.0\nFN:João\nTEL:+5511999999999\nEND:VCARD' }]
    }
})
await sock.sendMessage(jid, {
    location: { degreesLatitude: -23.55, degreesLongitude: -46.63, name: 'São Paulo' }
})
```

---

## 3. Mensagens especiais

```js
await sock.sendMessage(jid, { react: { text: '❤️', key: message.key } })
await sock.sendMessage(jid, { delete: message.key })
await sock.sendMessage(jid, { edit: message.key, text: 'Texto editado' })
await sock.sendMessage(jid, { image: buffer, viewOnce: true })
await sock.sendMessage(jid, { image: buffer, viewOnceV2: true })
await sock.sendMessage(jid, { image: buffer, caption: '!', spoiler: true })
await sock.sendMessage(jid, { image: buffer, groupStatus: true })
await sock.sendMessage(jid, { image: buffer, ephemeral: true })
await sock.sendMessage(jid, { sticker: buffer, isLottie: true })
await sock.sendMessage(jid, { text: '@all', mentionAll: true })
await sock.sendMessage(jid, {
    text: 'Confira!',
    externalAdReply: {
        title: 'Título', body: 'Descrição',
        thumbnail: bufferImg, mediaType: 1,
        sourceUrl: 'https://example.com',
        renderLargerThumbnail: true
    }
})
await sock.sendMessage(jid, {
    poll: { name: 'Pergunta?', values: ['A', 'B', 'C'], selectableCount: 1 }
})
const { generateForwardMessageContent, generateWAMessageFromContent } = require('supernova-baileys')
const fwd = generateForwardMessageContent(message, false)
const msg = generateWAMessageFromContent(jid, fwd, { quoted: m })
await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

---

## 4. Botões e interativos

```js
const { generateWAMessageFromContent, proto } = require('supernova-baileys')

const msg = generateWAMessageFromContent(jid, {
    viewOnceMessage: {
        message: {
            interactiveMessage: proto.Message.InteractiveMessage.create({
                header: { title: 'Título', hasMediaAttachment: false },
                body:   { text: 'Texto' },
                footer: { text: 'Rodapé' },
                nativeFlowMessage: { buttons: [ /* tipos abaixo */ ] }
            })
        }
    }
}, { quoted: m })

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

```js
{ name: 'quick_reply', buttonParamsJson: JSON.stringify({ display_text: 'OK', id: 'ok' }) }
{ name: 'cta_url',    buttonParamsJson: JSON.stringify({ display_text: 'Abrir', url: 'https://example.com' }) }
{ name: 'cta_copy',   buttonParamsJson: JSON.stringify({ display_text: 'Copiar', copy_code: 'CODIGO' }) }
{ name: 'cta_call',   buttonParamsJson: JSON.stringify({ display_text: 'Ligar', phone_number: '5511999999999' }) }
{
    name: 'single_select',
    buttonParamsJson: JSON.stringify({
        title: 'Escolher',
        sections: [{ title: 'Cat', rows: [{ header: 'Op1', title: 'Opção 1', description: 'Desc', id: 'op1' }] }]
    })
}
```

### Header com imagem + nativeFlow

```js
// Use `caption`, não `text` — `text` faz a lib pular o bloco do header
await sock.sendMessage(jid, {
    image:      { url: 'https://...' },
    caption:    'Texto do card',
    nativeFlow: [{ text: 'Botão', id: 'btn1' }]
})
```

### Carousel

```js
await sock.sendMessage(jid, {
    cards: [
        { image: buffer1, caption: 'Card 1', nativeFlow: [{ text: 'Ver', id: 'c1' }] },
        { image: buffer2, caption: 'Card 2', nativeFlow: [{ text: 'Ver', id: 'c2' }] },
    ],
    footer: 'Rodapé'
})
```

### Template Buttons / Sections

```js
await sock.sendMessage(jid, {
    text: 'Escolha:',
    templateButtons: [
        { text: 'Resposta', id: 'r1' },
        { text: 'Site', url: 'https://example.com' },
        { text: 'Ligar', call: '5511999999999' },
    ]
})

await sock.sendMessage(jid, {
    text: 'Selecione', buttonText: 'Ver opções',
    sections: [{ title: 'Cat', rows: [{ title: 'Item 1', description: 'Desc', id: 'i1' }] }]
})
```

---

## 5. Sticker Pack nativo

```js
await sock.sendMessage(jid, {
    cover:    bufferWebP,
    stickers: [
        { data: bufferWebP,  emojis: ['😂'] },
        { data: bufferAnima, emojis: ['🔥'] },
        { data: bufferPng,   emojis: ['✨'] },
    ],
    name:      'Nome do Pack',
    publisher: 'Autor',
})
```

`cover` e cada `stickers[].data` esperam **Buffer**. Máximo 60 figurinhas, até 1MB cada. Requer `sharp` ou `@napi-rs/image` para PNG.

---

## 6. Canais Newsletter

```js
await sock.sendMessage('120363...@newsletter', { text: 'Novidade!' })

const { generateWAMessage, generateMessageIDV2 } = require('supernova-baileys')
const fullMsg = await generateWAMessage(canalJid, { image: buffer, caption: 'Legenda' }, {
    upload: sock.waUploadToServer, userJid: sock.user.id,
    messageId: generateMessageIDV2(sock.user.id),
})
await sock.relayMessage(canalJid, fullMsg.message, { messageId: fullMsg.key.id })

const canal = await sock.newsletterCreate('Nome', 'Descrição')
await sock.newsletterFollow(jid)
await sock.newsletterUnfollow(jid)
await sock.newsletterMute(jid)
await sock.newsletterUnmute(jid)
const meta = await sock.newsletterMetadata('jid', jid)
await sock.newsletterUpdateName(jid, 'Novo Nome')
await sock.newsletterUpdateDescription(jid, 'Nova descrição')
await sock.newsletterUpdatePicture(jid, buffer)
await sock.newsletterRemovePicture(jid)
await sock.newsletterReactMessage(jid, serverId, '❤️')
const msgs = await sock.newsletterFetchMessages(jid, 30, 0, 0)
await sock.newsletterDelete(jid)
const { subscribers } = await sock.newsletterSubscribers(jid)
```

### Reencaminhar qualquer mídia marcada para um canal

Baixa a mídia de uma mensagem citada (texto, imagem, vídeo, áudio, sticker ou documento) e reenvia para o canal. Use `relayMessage` — é o único método que passa pelo `encodeNewsletterMessage` com os `extraAttrs` corretos (o `mediatype` no plaintext); `sendMessage` direto não faz isso para mídia em canal.

```js
const {
    downloadContentFromMessage,
    generateWAMessage,
    generateMessageIDV2,
} = require('supernova-baileys')

const canalJid = '120363...@newsletter'
const q        = quotedMsg          // a mensagem citada
const raw      = q.msg || {}
const type     = q.mtype || ''
const mime     = raw.mimetype || ''
const msgText  = q.text || raw.caption || ''

// ── TEXTO ────────────────────────────────────────────────────────────────
if (type === 'conversation' || type === 'extendedTextMessage' || (!mime && !raw.mediaKey && msgText)) {
    await sock.sendMessage(canalJid, { text: msgText || '.' })
    return
}

// ── mapeia o tipo de mídia ───────────────────────────────────────────────
const MEDIA_TYPE_MAP = {
    stickerMessage:  'sticker',
    imageMessage:    'image',
    videoMessage:    'video',
    audioMessage:    'audio',
    documentMessage: 'document',
}
const mediaType = MEDIA_TYPE_MAP[type] || (
    mime.startsWith('image/') ? 'image' :
    mime.startsWith('video/') ? 'video' :
    mime.startsWith('audio/') ? 'audio' : 'document'
)

// ── baixa a mídia ────────────────────────────────────────────────────────
const stream = await downloadContentFromMessage(
    { mediaKey: raw.mediaKey, directPath: raw.directPath, url: raw.url },
    mediaType
)
const chunks = []
for await (const chunk of stream) chunks.push(chunk)
const buffer = Buffer.concat(chunks)

// ── monta o content conforme o tipo ──────────────────────────────────────
let content
if (mediaType === 'sticker')  content = { sticker: buffer }
else if (mediaType === 'image') content = { image: buffer, caption: msgText }
else if (mediaType === 'video') content = { video: buffer, caption: msgText, gifPlayback: raw.gifPlayback || false }
else if (mediaType === 'audio') content = { audio: buffer, mimetype: mime || 'audio/mp4', ptt: raw.ptt || false }
else content = { document: buffer, mimetype: mime || 'application/octet-stream', fileName: raw.fileName || 'arquivo', caption: msgText }

// ── gera a mensagem (faz upload) e envia via relayMessage ────────────────
const fullMsg = await generateWAMessage(canalJid, content, {
    upload:    sock.waUploadToServer,
    userJid:   sock.user.id,
    messageId: generateMessageIDV2(sock.user.id),
})

await sock.relayMessage(canalJid, fullMsg.message, { messageId: fullMsg.key.id })
```

---

## 7. Enquetes com decrypt

```js
await sock.sendMessage(jid, {
    poll: { name: 'Pergunta?', values: ['A', 'B', 'C'], selectableCount: 1 }
})

const { getAggregateVotesInPollMessage } = require('supernova-baileys/lib/Utils/messages.js')
sock.ev.on('messages.update', async (updates) => {
    for (const { key, update } of updates) {
        if (!update.pollUpdates) continue
        const pollMsg = await store.loadMessage(key.remoteJid, key.id)
        if (!pollMsg?.message) continue
        const result = getAggregateVotesInPollMessage({
            message: pollMsg.message, pollUpdates: update.pollUpdates
        })
        // [{ name: 'A', voters: ['5511...@s.whatsapp.net'] }]
    }
})
```

---

## 8. AI Rich

```js
await sock.sendRich(jid, [
    sock.makeText('Acesse [nosso site](https://example.com).'),
    sock.makeCode('bash', 'npm i supernova-baileys'),
    sock.makeTable([['Nome', 'Status'], ['Botões', '✅']]),
    sock.makeList(['Item 1', 'Item 2']),
], quotedMsg, ['RICH_RESPONSE_CODE', 'RICH_RESPONSE_TABLE'])

await sock.sendRichText(jid, 'Texto com [link](https://example.com)', quotedMsg)
await sock.sendRichCode(jid, 'Título', 'javascript', 'const x = 1', quotedMsg)
await sock.sendRichList(jid, 'Lista', ['A', 'B'], quotedMsg)
```

---

## 9. LID / JID — Sistema avançado

O WhatsApp usa dois tipos de identificador:
- **JID** (`@s.whatsapp.net`) — baseado em número de telefone
- **LID** (`@lid`) — identificador opaco sem número

A partir da v1.0.6, a lib resolve automaticamente LID↔JID via `sharedLidPhoneCache`, inclusive ao buscar metadata de grupo (`groupMetadata`).

```js
const {
    lidToJid, resolveJid, resolveAll, normalizeJid, validateJid,
    getSenderInfo, sharedLidPhoneCache, isLidUser, isPnUser,
    getBotJid, setBotMap
} = require('supernova-baileys')

const jid = lidToJid('123456@lid')
const { jid, lid } = resolveAll('5511999999999@s.whatsapp.net')
const { jid, lid, isGroup } = getSenderInfo(message)

normalizeJid('5511999999999')  // → '5511999999999@s.whatsapp.net'
normalizeJid('123456@lid')     // → resolve via cache

sharedLidPhoneCache.set('123456@lid', '5511999999999@s.whatsapp.net')
const jid = sharedLidPhoneCache.getPhoneForLid('123456@lid')
const lid = sharedLidPhoneCache.getLidForPhone('5511999999999@s.whatsapp.net')
console.log('Cache size:', sharedLidPhoneCache.size)
```

> ⚠️ Identidades do próprio bot (`sock.user.id`/`.lid`) vêm com sufixo de dispositivo (`numero:N@dominio`). Pra comparar com `participants`, remova só o `:N` preservando o domínio: `jid.replace(/:\d+(?=@)/, '')` — **não use** `split(':')[0]`.

---

## 10. Username (@usuario)

```js
const { resolveUsername, isUsername } = require('supernova-baileys')

isUsername('@josue')   // true
const jid = await resolveUsername('@josue', sock.onWhatsApp.bind(sock))
if (jid) await sock.sendMessage(jid, { text: 'Olá!' })
```

---

## 11. MessageBuilder — Button, ButtonV2, Carousel, AIRich

```js
const { Button, ButtonV2, Carousel, AIRich } = require('supernova-baileys/lib/MB.cjs')
// O socket vai sempre no construtor: new ButtonV2(sock)
```

### ButtonV2

```js
const msg = new ButtonV2(sock)
msg.setTitle('Título'); msg.setBody('Corpo'); msg.setFooter('Rodapé')
msg.setThumbnail('https://exemplo.com/imagem.jpg')
msg.addButton('✅ Opção 1', 'opcao_1')
msg.addButton('❌ Opção 2', 'opcao_2')
await msg.send(jid, { quoted: m })
// clique chega como m.body === 'opcao_1'
```

### Button (native flow)

```js
const msg = new Button(sock)
msg.addReply('✅ Confirmar', 'confirmar')
msg.addUrl('🔗 Abrir', 'https://example.com')
msg.addCopy('📋 Copiar', 'PROMO2025')
msg.addCall('📞 Ligar', '5511999999999')
await msg.send(jid, { quoted: m })
```

### Carousel

```js
const msg = new Carousel(sock)
msg.setBody('Escolha:')
msg.card(c => c.image('https://...').title('Card 1').text('Desc').button('Ver', 'c1'))
msg.card(c => c.image('https://...').title('Card 2').text('Desc').button('Ver', 'c2'))
await msg.send(jid, { quoted: m })
```

### AIRich

```js
const msg = new AIRich(sock)
msg.addText('Acesse [Meu site](https://example.com).')
msg.addCode('javascript', `require('supernova-baileys')`)
msg.addTable([['Comando', 'Desc'], ['!menu', 'Menu principal']])
await msg.send(jid, { quoted: m })
```

---

## 12. Botões estendidos

```js
await sock.sendMessage(jid, { text: 'Mensagem', nativeFlow: [ /* botões */ ] })

{ text: '⏰ Me lembre', reminder: 'lembrete_id' }
{ text: '🔕 Cancelar', cancelReminder: 'lembrete_id' }
{ text: '📍 Endereço', address: true }
{ text: '📡 Localização', location: true }
{ text: '🛍️ Catálogo', catalog: '5511999999999@s.whatsapp.net' }
{ text: 'Copiar código', otp: '123456' }
{ text: '📞 Ligar', phoneNumber: '5511999999999' }
{ text: '🗑️ Limpar chat', clearChat: true }
{ text: '🔗 Abrir', urlBtn: 'https://example.com' }
```

### isSystemNotification

```js
sock.ev.on('messages.upsert', async ({ messages }) => {
    const msg = messages[0]
    if (msg.isSystemNotification) return
})
```

---

## 13. Grupos

```js
const meta  = await sock.groupMetadata(jid)
const grupo = await sock.groupCreate('Nome', ['5511...@s.whatsapp.net'])
await sock.groupParticipantsUpdate(jid, ['5511...@s.whatsapp.net'], 'add')
await sock.groupParticipantsUpdate(jid, ['5511...@s.whatsapp.net'], 'remove')
await sock.groupParticipantsUpdate(jid, ['5511...@s.whatsapp.net'], 'promote')
await sock.groupParticipantsUpdate(jid, ['5511...@s.whatsapp.net'], 'demote')
await sock.groupLeave(jid)
await sock.groupUpdateSubject(jid, 'Novo Nome')
await sock.groupUpdateDescription(jid, 'Nova descrição')
const code = await sock.groupInviteCode(jid)
await sock.groupRevokeInvite(jid)
await sock.groupAcceptInvite('CODIGO')
await sock.groupToggleEphemeral(jid, 86400)
const grupos = await sock.groupFetchAllParticipating()
```

---

## 14. Perfil e privacidade

```js
const url = await sock.profilePictureUrl(jid, 'image')
await sock.updateProfilePicture(jid, buffer)
await sock.updateProfileStatus('🤖 Bot ativo')
const [result] = await sock.onWhatsApp('5511999999999')
await sock.updateBlockStatus(jid, 'block')
await sock.updateBlockStatus(jid, 'unblock')
await sock.sendPresenceUpdate('composing', jid)
await sock.sendPresenceUpdate('available', jid)
await sock.presenceSubscribe(jid)
await sock.readMessages([message.key])
await sock.chatModify({ archive: true }, jid)
await sock.chatModify({ pin: true }, jid)
await sock.chatModify({ mute: 8 * 60 * 60 * 1000 }, jid)
await sock.logout()
```

---

## 15. Eventos do socket

```js
sock.ev.on('messages.upsert',          ({ messages, type }) => {})
sock.ev.on('messages.update',           (updates) => {})
sock.ev.on('messages.delete',           (item) => {})
sock.ev.on('messages.reaction',         (reactions) => {})
sock.ev.on('messages.decrypt-failed',   (failInfo) => {}) // ver seção 20
sock.ev.on('presence.update',           ({ id, presences }) => {})
sock.ev.on('groups.update',             (updates) => {})
sock.ev.on('group-participants.update', ({ id, participants, action }) => {})
sock.ev.on('contacts.update',           (contacts) => {})
sock.ev.on('connection.update',         ({ connection, lastDisconnect, qr }) => {})
sock.ev.on('creds.update',              saveCreds)
sock.ev.on('call', (calls) => {
    for (const call of calls) {
        if (call.status === 'offer') sock.rejectCall(call.id, call.from)
    }
})
```

---

## 16. Utilitários

```js
const { downloadMediaMessage } = require('supernova-baileys')
const buffer = await downloadMediaMessage(message, 'buffer', {})

const { generateWAMessage, generateWAMessageFromContent, generateMessageIDV2 } = require('supernova-baileys')
const { jidNormalizedUser, isJidGroup, isJidNewsletter, isLidUser, isPnUser } = require('supernova-baileys')

// Detectar dispositivo — analisa o ID DA MENSAGEM, não o JID
const { getDevice } = require('supernova-baileys')
const device = getDevice(message.key.id) // 'android' | 'ios' | 'web' | 'unknown'
```

---

## 17. Fixar / Desfixar mensagens

```js
await sock.sendMessage(jid, { pin: quotedMsg.key, type: 1 }) // PIN_FOR_ALL
await sock.sendMessage(jid, { pin: quotedMsg.key, type: 2 }) // UNPIN_FOR_ALL
```

---

## 18. Resolução de nomes (getName)

```js
const { getName } = require('supernova-baileys')
const nome = getName(msg, contactStore)
// Prioridade: contato salvo → verifiedName → pushName → @lid → telefone → "Usuário desconhecido"
```

---

## 19. PTT real com qualquer formato

```js
// Qualquer formato de entrada — a lib converte via ffmpeg automaticamente
await sock.sendMessage(jid, { audio: { url: 'https://musica.mp3' }, ptt: true })
```

A lib detecta a extensão real da fonte (não o `mimetype` declarado) e converte pra mono/16kHz opus quando necessário. Requer `ffmpeg` com `libopus`.

---

## 20. Guard de pagamento stealth (anti-fraude)

```js
const { bindPaymentGuard } = require('supernova-baileys')

bindPaymentGuard(sock, {
    isPaymentMessage: (webMessage) => { /* sua lógica */ },
    recordEnvelope:  (webMessage, isPayment) => { /* seu registro */ },
    treatDecryptFailureAsSuspicious: true,
    onDetect: (detection) => {
        // detection.type: 'direct' | 'edited' | 'undecryptable'
    }
})
```

| Caminho | Evento | Garantia |
|---|---|---|
| Mensagem direta | `messages.upsert` | Roda detector no conteúdo |
| Mensagem editada | `messages.update` | Extrai `editedMessage` e roda detector |
| Falha de decrypt | `messages.decrypt-failed` | Nunca ignora silenciosamente |

---

## 21. Bad MAC Handler — sessões Signal

```js
const { badMacHandler } = require('supernova-baileys')

if (badMacHandler.isBadMacError(error)) {
    badMacHandler.handleError(error, 'contexto')
}
badMacHandler.clearProblematicSessionFiles() // preserva creds.json
```

---

## 22. Resolução LID → telefone via grupo

```js
const { resolveLidPhoneFromGroup } = require('supernova-baileys')
const telefone = await resolveLidPhoneFromGroup(sock, groupJid, lid)
```

Força resolução de `@lid` → telefone via `groupMetadata` — útil quando o cache ainda não tem aquele par.

---

## 23. Versão do WhatsApp sempre atualizada

```js
const { getBestWaVersion } = require('supernova-baileys')
const { version, isLatest, source } = await getBestWaVersion()
// tenta web.whatsapp.com → GitHub → fallback fixo (avisando explicitamente)
```

---

## 24. WhatsApp Flows — Formulários interativos

> Requer `flow_id` aprovado no Meta Business Manager.

```js
const { generateWAMessageFromContent } = require('supernova-baileys')

const formMsg = generateWAMessageFromContent(jid, {
    viewOnceMessage: {
        message: {
            messageContextInfo: { deviceListMetadata: {}, deviceListMetadataVersion: 2 },
            interactiveMessage: {
                body: { text: 'Preencha seus dados.' },
                nativeFlowMessage: {
                    buttons: [{
                        name: 'galaxy_message',
                        buttonParamsJson: JSON.stringify({
                            flow_message_version: '4',
                            flow_id: 'SEU_FLOW_ID',
                            flow_action_payload: {
                                screen: 'contact_details',
                                data: { full_name_visible: true, email_visible: true }
                            },
                            flow_cta: '__localize:FLOWS_SIGN_UP_BUTTON_TITLE',
                            flow_action: 'navigate',
                            flow_token: 'T0ZGRVJfU0lHTlVQ'
                        })
                    }],
                    messageParamsJson: '{}'
                }
            }
        }
    }
}, { userJid: sock.user.id })

await sock.relayMessage(jid, formMsg.message, { messageId: formMsg.key.id })
```

### Recebendo a resposta

```js
sock.ev.on('messages.upsert', async ({ messages }) => {
    const m = messages[0]
    const nfr = m.message?.interactiveResponseMessage?.nativeFlowResponseMessage
    if (nfr?.name !== 'galaxy_message' || !nfr?.paramsJson) return

    const parsed   = JSON.parse(nfr.paramsJson)
    if (!parsed.wa_flow_response_params) return

    const flowId  = parsed.wa_flow_response_params.flow_id
    const screens = JSON.parse(parsed.wa_flow_response_params.response_message).screens || []

    const campos = {}
    for (const screen of screens) {
        for (const comp of (screen.components || [])) {
            if (comp.name && comp.value !== undefined && comp.value !== '')
                campos[comp.name] = comp.value
        }
    }

    if (flowId === 'SEU_FLOW_ID') {
        let resposta = 'Formulário recebido!\n\n'
        if (campos.full_name) resposta += `Nome: ${campos.full_name}\n`
        if (campos.email)     resposta += `Email: ${campos.email}\n`
        await sock.sendMessage(m.key.remoteJid, { text: resposta }, { quoted: m })
    }
})
```

---

## 25. Mensagens agendadas

Sistema de agendamento em memória. Auto-inicia o timer quando há mensagens na fila, auto-para quando a fila esvazia.

```js
const { createMessageScheduler } = require('supernova-baileys')

const scheduler = createMessageScheduler(
    (jid, content) => sock.sendMessage(jid, content),
    {
        onSent:   (s, msg) => console.log(`Enviado pra ${s.jid} — ID: ${s.id}`),
        onFailed: (s, err) => console.error(`Falhou: ${err.message}`)
    }
)

// Agendar para data/hora específica
const entry = scheduler.schedule(
    '5511999999999@s.whatsapp.net',
    { text: 'Feliz Aniversário! 🎂' },
    new Date('2026-12-25T09:00:00')
)
console.log('Agendado com ID:', entry.id)

// Agendar com delay (30 minutos)
scheduler.scheduleDelay(jid, { text: 'Lembrete!' }, 30 * 60 * 1000)

// Agendar qualquer tipo de mensagem
scheduler.schedule(groupJid, {
    image: { url: './promo.jpg' },
    caption: 'Promoção de fim de semana!'
}, new Date('2026-12-20T08:00:00'))

// Cancelar um agendamento
scheduler.cancel(entry.id)

// Cancelar todos de um JID
scheduler.cancelForJid(jid)

// Ver pendentes
const pendentes = scheduler.getPending()

// Parar/retomar
scheduler.stop()
scheduler.start()

// Limpar tudo
scheduler.clearAll()
```

**Objeto retornado:**
```js
{
    id:            'sched_1782000000000_a3f2b1',
    jid:           '5511...@s.whatsapp.net',
    content:       { text: '...' },
    scheduledTime: Date,
    createdAt:     Date,
    status:        'pending' | 'sent' | 'failed' | 'cancelled',
    messageId:     '...',  // preenchido após envio
    error:         '...'   // preenchido em caso de falha
}
```

---

## 26. Status em grupo (GroupStatusMessageV2)

Posta conteúdo como status dentro de um grupo — texto, imagem, vídeo ou áudio. Suporta modo **Close Friends** (apenas amigos próximos), usando o mesmo mecanismo do status nativo do WhatsApp.

```js
const { generateWAMessageFromContent, prepareWAMessageMedia, downloadMediaMessage } = require('supernova-baileys')
const crypto = require('crypto')

// ── Texto para todos do grupo ────────────────────────────────────────────────
const messageSecret = crypto.randomBytes(32)

const msg = generateWAMessageFromContent(jid, {
    messageContextInfo: { messageSecret },
    groupStatusMessageV2: {
        message: {
            extendedTextMessage: {
                text: 'Olá, grupo! 👋',
                contextInfo: { isGroupStatus: true }
            },
            messageContextInfo: { messageSecret }
        }
    }
}, {})

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

```js
// ── Texto apenas para Amigos Próximos (Close Friends) ────────────────────────
const messageSecret = crypto.randomBytes(32)

const msg = generateWAMessageFromContent(jid, {
    messageContextInfo: { messageSecret },
    groupStatusMessageV2: {
        message: {
            extendedTextMessage: {
                text: 'Só pra você que é chegado 🤫',
                contextInfo: {
                    isGroupStatus: true,
                    statusAudienceMetadata: { audienceType: 1 } // 1 = Close Friends
                }
            },
            messageContextInfo: { messageSecret }
        }
    }
}, {})

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

```js
// ── Imagem para todos do grupo ───────────────────────────────────────────────
const messageSecret = crypto.randomBytes(32)

const prep = await prepareWAMessageMedia(
    { image: buffer },
    { upload: sock.waUploadToServer }
)

const msg = generateWAMessageFromContent(jid, {
    messageContextInfo: { messageSecret },
    groupStatusMessageV2: {
        message: {
            imageMessage: {
                ...prep.imageMessage,
                caption:    'Legenda da imagem',
                contextInfo: { isGroupStatus: true }
            },
            messageContextInfo: { messageSecret }
        }
    }
}, {})

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

```js
// ── Imagem apenas para Amigos Próximos ───────────────────────────────────────
const messageSecret = crypto.randomBytes(32)

const prep = await prepareWAMessageMedia(
    { image: buffer },
    { upload: sock.waUploadToServer }
)

const msg = generateWAMessageFromContent(jid, {
    messageContextInfo: { messageSecret },
    groupStatusMessageV2: {
        message: {
            imageMessage: {
                ...prep.imageMessage,
                caption:    'Só pra chegados 🤫',
                contextInfo: {
                    isGroupStatus: true,
                    statusAudienceMetadata: { audienceType: 1 }
                }
            },
            messageContextInfo: { messageSecret }
        }
    }
}, {})

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

```js
// ── Vídeo ─────────────────────────────────────────────────────────────────────
const messageSecret = crypto.randomBytes(32)

const prep = await prepareWAMessageMedia(
    { video: buffer },
    { upload: sock.waUploadToServer }
)

const msg = generateWAMessageFromContent(jid, {
    messageContextInfo: { messageSecret },
    groupStatusMessageV2: {
        message: {
            videoMessage: {
                ...prep.videoMessage,
                caption:    'Legenda do vídeo',
                contextInfo: { isGroupStatus: true }
            },
            messageContextInfo: { messageSecret }
        }
    }
}, {})

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

```js
// ── Áudio ─────────────────────────────────────────────────────────────────────
const messageSecret = crypto.randomBytes(32)

const prep = await prepareWAMessageMedia(
    { audio: buffer, mimetype: 'audio/mp4' },
    { upload: sock.waUploadToServer }
)

const msg = generateWAMessageFromContent(jid, {
    messageContextInfo: { messageSecret },
    groupStatusMessageV2: {
        message: {
            audioMessage: {
                ...prep.audioMessage,
                contextInfo: { isGroupStatus: true }
            },
            messageContextInfo: { messageSecret }
        }
    }
}, {})

await sock.relayMessage(jid, msg.message, { messageId: msg.key.id })
```

**Pontos importantes:**
- `messageSecret` deve ser um `Buffer` de 32 bytes gerado com `crypto.randomBytes(32)` — cada postagem precisa de um novo secret
- `audienceType: 1` ativa o modo Close Friends; omitir `statusAudienceMetadata` posta para todos do grupo
- Para repostar uma mensagem citada (quoted), baixe a mídia com `downloadMediaMessage` antes de fazer o `prepareWAMessageMedia`
- O `groupStatus: true` no `sendMessage` simples (seção 3) existe como atalho, mas para controle de Close Friends e repost de mídias, use o `groupStatusMessageV2` direto como mostrado acima

---

## 27. Figurinha de Avatar (isAvatar)

A partir da v1.0.8, a lib suporta o envio de figurinhas com metadata de **avatar** do WhatsApp — o tipo que carrega os campos `is-avatar-sticker`, `avatar-sticker-style`, etc. Basta passar `isAvatar: true` no `sendMessage`.

O EXIF de avatar é injetado diretamente nos bytes do container WebP (RIFF), **sem reprocessar a imagem** (a animação é preservada) e **sem depender de bibliotecas externas** como `node-webpmux`.

```js
// envio básico — usa o metadata de avatar padrão
await sock.sendMessage(jid, {
    sticker:  buffer,     // Buffer do webp
    isAvatar: true
})
```

### Customizar nome do pack e autor

```js
await sock.sendMessage(jid, {
    sticker:         buffer,
    isAvatar:        true,
    stickerPackName: 'Meu Pack',   // opcional
    stickerAuthor:   'Meu Nome',      // opcional
    stickerPackId:   'systemzone'     // opcional — default gerado
})
```

### Metadata injetado

Quando `isAvatar: true`, a lib injeta o EXIF de avatar no webp (os campos de nome/autor/id são substituídos pelos que você passar):

```json
{
  "sticker-pack-name": "Meu Pack",
  "sticker-pack-publisher": "Meu Nome",
  "is-avatar-sticker": 1,
  "avatar-sticker-template-id": "whatsapp",
  "is-ai-sticker": 1,
  "is-avatar-country-sticker": 1,
  "is-avatar-instant-sticker": 1,
  "sticker-maker-source-type": 4,
  "is-avatar-social-sticker": 1,
  "avatar-sticker-style": "whatsapp",
  "avatar-sticker-revision-id": "2026",
  "is-from-user-created-pack": 1,
  "origin-pack-id": "whatsapp",
  "is-text-sticker": 1
}
```

### Exemplo real — roubar figurinha e reenviar como avatar

```js
const { downloadContentFromMessage } = require('supernova-baileys')

const stream = await downloadContentFromMessage(stickerMsg, 'sticker')
let buffer = Buffer.from([])
for await (const chunk of stream) buffer = Buffer.concat([buffer, chunk])

await sock.sendMessage(jid, {
    sticker:         buffer,
    isAvatar:        true,
    stickerPackName: 'Roubada',
    stickerAuthor:   'Meu Nome',
}, { quoted: m })
```

> **Notas:**
> - Se já existir um chunk EXIF no webp original, ele é removido antes de injetar o novo (não duplica).
> - Funciona com figurinhas estáticas e animadas — os frames não são tocados, só o metadata.
> - Diferente de `isLottie`, o `isAvatar` envia um `stickerMessage` webp normal (não um `lottieStickerMessage`), que é o formato que renderiza corretamente no envio.

---

## 28. Álbum (múltiplas mídias agrupadas)

Envia várias imagens e/ou vídeos agrupados num único bloco visual (carrossel de mídia), como o WhatsApp faz quando você seleciona várias fotos de uma vez.

### Uso simples com `album`

A forma recomendada. Passe um array de itens `{ image }` ou `{ video }` — a lib conta os tipos e monta o `albumMessage` sozinha.

```js
await sock.sendMessage(jid, {
    album: [
        { image: buffer1 },
        { image: { url: 'https://.../foto2.jpg' } },
        { video: bufferVideo },
    ]
}, { quoted: m })
```

**Regras:**
- Mínimo de **2 itens** (imagem + imagem, imagem + vídeo, etc). Menos que isso lança erro.
- Cada item aceita `Buffer`, `{ url }` ou `{ stream }`, igual às mídias normais.
- Imagens e vídeos podem ser misturados livremente no mesmo álbum.

### Álbum com legenda

O álbum em si não tem campo de legenda. Para acompanhar de um texto, envie a legenda como mensagem separada logo em seguida:

```js
await sock.sendMessage(jid, {
    album: [{ image: img1 }, { image: img2 }]
}, { quoted: m })

await sock.sendMessage(jid, { text: legenda }, { quoted: m })
```

### Álbum a partir de URLs remotas

Útil quando a mídia vem de uma API (galeria, slides, carrossel):

```js
const urls = ['https://.../1.jpg', 'https://.../2.jpg', 'https://.../3.jpg']

await sock.sendMessage(jid, {
    album: urls.map(url => ({ image: { url } }))
}, { quoted: m })
```

Para uma lista que pode conter imagens **e** vídeos, decida o tipo por item:

```js
const itens = midias.map(m2 => {
    const ehVideo = /\.mp4($|\?)/i.test(m2.url)
    return ehVideo ? { video: { url: m2.url } } : { image: { url: m2.url } }
})

await sock.sendMessage(jid, { album: itens }, { quoted: m })
```

### Controle manual com `albumMessage`

Se precisar montar o proto manualmente (por exemplo, mídia já preparada com `prepareWAMessageMedia`), pode passar `albumMessage` como array diretamente. Nesse modo você controla cada item, mas perde a contagem automática de tipos que o `album` faz.

```js
await sock.sendMessage(jid, {
    albumMessage: [
        { image: { url: url1 } },
        { image: { url: url2 } },
    ]
}, { quoted: m })
```

> Prefira `album` sempre que possível — ele valida o mínimo de 2 itens e preenche `expectedImageCount` / `expectedVideoCount` corretamente, o que faz o carrossel renderizar direito em todos os clientes.

---

## 29. Chamadas de voz e vídeo (calls)

Sistema nativo de chamada de voz e **vídeo** (novidade do Supernova/baileys: envio de vídeo H.264 dentro da chamada). Liga sozinho em todo `makeWASocket`, sem precisar de nenhuma configuração. O estado de cada chamada fica em `sock.calls`, indexado pelo `callId`.

Requer `werift-dtls` e `werift-sctp` (já são dependências da lib, instaladas junto). Pra tocar áudio numa chamada, instala também `opusscript` (peer dependency opcional).

### Ligar (1:1)

```js
const { callId, callCreator } = await sock.startCall(jid, originChatId)
```

`originChatId` é opcional. Se não passar, usa o próprio `jid` alvo. Serve pra você saber depois em qual conversa avisar o resultado da chamada.

> Prefira passar o alvo como `@lid`. Nos testes, o servidor do WhatsApp recusou (erro `439`) ofertas endereçadas pelo número de telefone (`@s.whatsapp.net`). Se você só tem o número, resolva o LID antes, por exemplo com `sock.onWhatsApp(numero)` (campo `lid`) ou `sock.signalRepository.lidMapping.getLIDForPN(jid)`.

### Ligar em grupo

```js
const { callId, participantCount } = await sock.startGroupCall(groupJid, originChatId)
```

O grupo precisa ter pelo menos 2 outros participantes com LID já resolvido pelo WhatsApp. Se ainda faltar resolver, a chamada não abre e um erro claro é lançado explicando isso.

### Entrar por link de chamada

```js
const result = await sock.joinCallLink('https://call.whatsapp.com/voice/...')

if (result.ok) {
    console.log('Entrou na call', result.callId)
} else {
    console.log('Não entrou:', result.reason) // 'sala de espera', 'timeout', etc
}
```

Aceita tanto o link completo quanto só o token. Se a call estiver numa sala de espera aguardando admissão, `result.ok` vem `false` e `result.reason` explica o motivo.

### Encerrar

```js
await sock.endCall(callId)
```

Manda o `terminate` pro servidor e limpa o registro em `sock.calls`.

### Tocar áudio na chamada

```js
sock.playCallAudio(callId, pcmBuffer) // PCM s16le, mono, 16kHz
sock.stopCallAudio(callId)
```

`pcmBuffer` precisa estar exatamente nesse formato (PCM cru, canal único, 16000Hz, 16 bits por amostra). Converta com `ffmpeg` antes se sua fonte for mp3, ogg ou qualquer outro formato:

```bash
ffmpeg -i entrada.mp3 -f s16le -ac 1 -ar 16000 saida.pcm
```

Enquanto nenhuma faixa está tocando, a chamada mantém um fluxo de silêncio contínuo. Isso é proposital: a conexão precisa ficar sempre mandando pacote, senão o relay derruba.

### Chamada de vídeo (experimental)

Depois que a chamada conecta, `sock.calls[callId].video` fica disponível (antes disso ele é `undefined`, então espere a chamada ser atendida ou teste em loop curto). A sessão de vídeo nasce **parada**: nada é enviado até você chamar `start()`.

```js
const call = sock.calls[callId]

call.video.start('teste')                 // padrão de teste do ffmpeg (sem arquivo)
call.video.start('./imagem.png')          // imagem parada
call.video.start('./video.mp4', { fps: 10, kbps: 80, largura: 320, altura: 240, loop: true })

call.video.ativo()   // true se está enviando
call.video.stop()    // para de enviar (a chamada continua)
```

- `fonte` pode ser `'teste'`, uma imagem (`png`, `jpg`, `jpeg`, `webp`, `bmp`, `gif`) ou um vídeo (arquivo ou URL aceita pelo ffmpeg).
- Opções: `largura` e `altura` (padrão 320x240), `fps` (padrão 10), `kbps` (padrão 80) e `loop` (padrão `true`).
- Requer `ffmpeg` instalado com suporte a `libx264`. A resolução e o bitrate padrão são baixos de propósito, pra caber no relay do WhatsApp.

#### Reproduzir Mídia Completa (Áudio + Vídeo sincronizados - Estilo YouTube)

Agora é possível tocar vídeos com áudio perfeitamente sincronizados usando o novo método unificado `sock.playCallMedia`:

```js
// Reproduzir vídeo ou stream direto com áudio sincronizado e preset de qualidade
await sock.playCallMedia(callId, 'https://exemplo.com/video.mp4', {
    preset: '480p', // 'low', '360p', '480p' ou '720p'
    loop: false,
    onEnd: (code) => console.log('Vídeo terminou!')
})

// Parar vídeo e áudio juntos:
sock.stopCallMedia(callId)
```

**Presets de Qualidade disponíveis:**
- `'low'`: 320x240 @ 15fps, 120 kbps (para redes lentas)
- `'360p'`: 640x360 (16:9) @ 20fps, 280 kbps
- `'480p'`: 854x480 (16:9) @ 24fps, 450 kbps (recomendado / excelente nitidez)
- `'720p'`: 1280x720 (HD) @ 30fps, 800 kbps (alta qualidade)

#### Modo Avançado / Manual (Vídeo com extração manual de áudio)

O vídeo e o áudio vão por caminhos separados, então caso queira controlar individualmente:

```js
const call = sock.calls[callId]
const pcm = await call.video.extrairAudioPcm('./video.mp4')

call.video.start('./video.mp4', { preset: '480p', loop: !pcm })
if (pcm) setTimeout(() => sock.playCallAudio(callId, pcm), 350)
```

Por padrão o áudio passa por um filtro (corta graves e agudos que o Opus de 16 kHz não leva, nivela o volume e limita o pico). Se o filtro falhar ou o resultado ficar mudo, ele cai pro áudio cru. Se o pico encostar em 0 dBFS, o ganho é reduzido pra evitar distorção.

#### Como funciona por dentro

O ffmpeg gera H.264 (perfil Main, sem B-frames, um slice por quadro). A lib separa os NALs e empacota em RTP conforme a RFC 6184: SPS e PPS vão num STAP-A e cada quadro vai em pacote único ou fragmentado em FU-A (até cerca de 900 bytes por pacote), com payload type 97. Cada pacote é cifrado com SRTP ponta a ponta e enviado pelo DataChannel da chamada. A chave acompanha o rekey da chamada automaticamente.

#### Variáveis de ambiente (todas opcionais)

| Variável | Efeito |
|---|---|
| `CALL_VIDEO_FPS` | quadros por segundo padrão (10) |
| `CALL_VIDEO_KBPS` | bitrate padrão em kbps (80) |
| `CALL_VIDEO_KEYINT` | segundos entre keyframes (2) |
| `CALL_VIDEO_INTRA=1` | usa intra-refresh no lugar de keyframes grandes (experimento) |
| `CALL_AUDIO_FILTRO` | troca o filtro de áudio do ffmpeg usado por `extrairAudioPcm`; vazio desliga |
| `CALL_AUDIO_KBPS` | bitrate do Opus nas faixas de áudio (32) |
| `CALL_AUDIO_FEC=0` | desliga o FEC do áudio |

#### Capturar o vídeo que chega (depuração)

Pra analisar o vídeo que o outro lado envia, ligue os dois dumps antes de iniciar o bot:

```bash
CALL_RTP_DUMP=1 CALL_VIDEO_DUMP=1 node index.js
```

Isso grava `debug-rtp.log` (resumo dos pacotes RTP decifrados) e `debug-video.bin` (pacotes de vídeo decifrados) na pasta de trabalho. Cada registro do `.bin` é: tamanho (4 bytes, big-endian) + `seq` (2) + `timestamp` (4) + `marker` (1) + payload RTP. Dá pra remontar o H.264 e assistir:

```bash
node reassemble-h264.js debug-video.bin saida.h264   # junta STAP-A, NAL simples e FU-A em Annex-B
ffplay -f h264 saida.h264
```

> O `reassemble-h264.js` é um script de apoio e não faz parte do pacote publicado. Use os dumps só pra depuração: eles contêm o vídeo da chamada em claro.

#### Avisar que a câmera está ligada (opcional)

Num bot de teste, antes de enviar o vídeo, mandamos pro outro lado um nó `<video state="1">` (e `state="0"` ao parar), como o celular faz. O servidor confirma o nó normalmente quando o destino é o `@lid` do participante:

```js
const crypto = require('crypto')

await sock.sendNode({
    tag: 'call',
    attrs: { to: sock.calls[callId].peer, id: crypto.randomBytes(8).toString('hex').toUpperCase() },
    content: [{
        tag: 'video',
        attrs: { 'call-id': callId, 'call-creator': sock.calls[callId].callCreator, 'transaction-id': '1', device_orientation: '0', state: '1' }
    }]
})
```

Isso é um recurso de bastidor, ainda não embutido na lib, e o comportamento do cliente do outro lado pode variar conforme a versão do WhatsApp.

### Eventos

```js
sock.ev.on('call', (calls) => {
    for (const call of calls) {
        console.log(call.id, call.status) // offer, accept, reject, timeout, terminate
        if (call.status === 'offer') sock.rejectCall(call.id, call.from)
    }
})
```

Esse é o evento padrão do Baileys, sem nada de especial nele. `sock.calls[call.id]` tem o resto do estado (peer, callCreator, isGroup, pids conectados de grupo, entre outros).

### Reconexão automática

Toda chamada de grupo é vigiada sozinha por um watchdog interno: se o roster mudar (alguém entrando ou saindo) ou a chamada estiver perto de um limite conhecido da própria plataforma pra dispositivo companion, ela reconecta na hora, sem precisar de nenhum código seu pra isso.

### Log

Todo log de chamada passa pelo `logger` do próprio socket (o mesmo que você passa em `logger` no `makeWASocket`). Não existe arquivo de log separado.

---

## 30. Visualização única, status e envelopes atuais

Esta seção documenta os envelopes de mensagem suportados pelo código do Supernova. O envio e a recepção são comportamentos diferentes: o WhatsApp decide quais dispositivos vinculados recebem o conteúdo de visualização única.

### 30.1. Enviar mídia de visualização única

O Supernova aceita três envelopes:

```js
// Envelope clássico
await sock.sendMessage(jid, { image: buffer, viewOnce: true })

// Envelope V2
await sock.sendMessage(jid, { image: buffer, viewOnceV2: true })

// V2 Extension — também usado em cenários de áudio de visualização única
await sock.sendMessage(jid, {
  audio: audioBuffer,
  ptt: true,
  viewOnceV2Extension: true
})
```

As opções também podem ser combinadas com conteúdo de mídia compatível, respeitando as regras do próprio WhatsApp. O tipo TypeScript inclui `viewOnce`, `viewOnceV2` e `viewOnceV2Extension`.

### 30.2. Receber e desembrulhar mensagens

`normalizeMessageContent(message.message)` percorre até cinco envelopes aninhados e devolve o conteúdo interno. A implementação inclui:

- `ephemeralMessage` — mensagens temporárias;
- `viewOnceMessage`, `viewOnceMessageV2` e `viewOnceMessageV2Extension`;
- `documentWithCaptionMessage`;
- `editedMessage`;
- `associatedChildMessage`;
- `groupStatusMessage` e `groupStatusMessageV2`;
- `lottieStickerMessage`.

Exemplo:

```js
import { normalizeMessageContent, getContentType } from 'supernova-baileys'

sock.ev.on('messages.upsert', ({ messages }) => {
  for (const message of messages) {
    const content = normalizeMessageContent(message.message)
    console.log('Tipo interno:', getContentType(content))
  }
})
```

**Limitação do WhatsApp:** em algumas contas/versões, o WhatsApp não entrega o conteúdo view-once a companions identificados como desktop. A opção Android abaixo pode permitir que a sessão seja identificada como um dispositivo Android, mas exige desvincular e parear novamente e não é garantia universal. Mensagens que o servidor não distribui não podem ser recuperadas pela biblioteca.

### 30.3. Identificação de companion Android/iOS

```js
import makeWASocket, { Browsers } from 'supernova-baileys'

// Android — útil quando é necessário testar a recepção de view-once
const sock = makeWASocket({
  auth: state,
  browser: Browsers.android('Chrome')
})

// Descriptor iOS — identificação de plataforma, não um bypass de restrições
const iosBrowser = Browsers.ios('Safari')
```

Para testar o modo Android, crie uma sessão nova ou desvincule o dispositivo e faça o pareamento novamente. Não altere a identificação de browser numa sessão já pareada esperando que o WhatsApp passe imediatamente a distribuir mensagens que antes não enviava. Contas WhatsApp Business podem ter restrições próprias de pareamento.

### 30.4. Status pessoal e lista de audiência

Status pessoal continua a ser enviado para `status@broadcast`. Use `statusJidList` para definir os destinatários explícitos:

```js
await sock.sendMessage('status@broadcast', {
  text: 'Olá!',
  backgroundColor: '#075E54',
  font: 3
}, {
  statusJidList: ['258XXXXXXXXX@s.whatsapp.net']
})
```

### 30.5. Status dentro de grupos

O Supernova suporta o envio por `groupStatus: true` e a estrutura `groupStatusMessageV2`. O status de grupo é diferente de uma mensagem normal enviada ao chat: é um status/story associado ao grupo.

```js
// Atalho para texto ou mídia compatível
await sock.sendMessage(groupJid, {
  image: imageBuffer,
  caption: 'Status do grupo',
  groupStatus: true
})
```

Para definir explicitamente Close Friends ou construir a mensagem interna, use `groupStatusMessageV2` e `relayMessage`, conforme os exemplos completos da seção 26. Cada publicação deve usar um `messageSecret` novo de 32 bytes.

### 30.6. Receber status de contactos e status de grupo

Os stanzas `<status>` são encaminhados pelo mesmo pipeline de processamento de mensagens: desencriptação, `messages.upsert` e ACK. Isto é importante porque status de grupo cifrados podem chegar como stanzas de status, não apenas como `<message>`.

Para detetar o status antes de o desembrulhar, verifica `groupStatusMessageV2` ou `groupStatusMessage` no conteúdo original. Para obter o conteúdo interno, usa `normalizeMessageContent`.

**Nota:** a entrega real depende do formato enviado pelo WhatsApp e da versão do cliente. A implementação do parser não garante que todas as contas recebam todos os tipos de status.

---

## Changelog

### v1.3.5
- **Noise handshake:** valida a cadeia completa de certificados do servidor WhatsApp, incluindo assinaturas do certificado intermediário e leaf e correspondência da chave estática.
- **Downloads de mídia:** restringe URLs e redirects a hosts HTTPS de mídia do WhatsApp, remove credenciais em mudanças de origem, bloqueia destinos DNS privados com ligação da conexão ao IP validado e verifica o MAC HMAC-SHA256 antes de concluir downloads completos.
- **SSRF e previews:** as ligações de preview usam redirects manuais e a resolução DNS segura do runtime Node do link-preview-js; downloads de thumbnails também passam pelo dispatcher com DNS público fixado.
- **Isolamento de eventos:** erros síncronos e assíncronos em handlers de stanzas são registados sem impedir que os outros handlers recebam a mesma stanza.
- **Auth state:** normaliza também barras invertidas nos nomes dos ficheiros para impedir traversal em Windows.
- **Dependências:** atualiza libsignal para 6.0.1, ws para 8.21.0, protobufjs para 7.6.5 e music-metadata para 11.16.0.


### v1.3.5
- **Recepção de status atualizada:** stanzas `<status>` passam pelo pipeline normal de decrypt, upsert e ACK, incluindo status de grupo cifrados.
- **Desembrulho de mensagens:** `normalizeMessageContent` também abre `associatedChildMessage`, `groupStatusMessage` e `groupStatusMessageV2`, além dos envelopes view-once existentes.
- **Browsers.android()/ios():** helpers e tipos TypeScript adicionados; Android documentado como opção experimental para testar a recepção de view-once, que pode exigir novo pareamento.
- **Tipos TypeScript:** adicionadas as flags `viewOnceV2`, `viewOnceV2Extension`, `groupStatus`, `ephemeral`, `spoiler`, `isLottie` e `isAvatar`.
- **Confiabilidade no envio privado:** removido o cache positivo local de sessões Signal; cada envio valida a sessão no armazenamento criptográfico.
- **Documentação:** exemplos de JID privado, status pessoal, status de grupo, Close Friends e limites de entrega view-once.

### v1.2.0
- **Auditoria e limpeza de código de terceiros.** Foram removidos: a conexão remota (signal stream) que seguia canais e reagia a mensagens por ordem de um servidor externo, o helper `channel-e` (seguir/reagir em massa com vários sockets), o método `sendPerplexity` (enviava o texto do usuário a um servidor externo), a constante `DONATE_URL`, o canal de newsletter fixo no código de eventos, metadados de newsletter falsos nos itens de álbum, links e créditos de terceiros, e o arquivo `messages-recv.js.bak`. O módulo interno `hzxx` virou `message-extras`.
- `makeWASocket` não abre nenhuma conexão de rede além da conexão real com o WhatsApp.
- Extração de thumbnail de vídeo usa `execFile` (sem interpolar caminho em comando de shell).
- **Nova identidade: Supernova/baileys** (pacote `supernova-baileys`, distribuído via GitHub), com créditos para [itz_d4m0cl3s](https://www.instagram.com/itz_d4m0cl3s/).
- **Chamadas de vídeo (H.264).** `sock.calls[callId].video` envia teste, imagem ou vídeo dentro da chamada (`start`, `stop`, `ativo`) e `extrairAudioPcm` prepara o áudio do arquivo pra tocar junto. Documentado na seção 29, com dumps de depuração (`CALL_RTP_DUMP`, `CALL_VIDEO_DUMP`).
- Badge do Node corrigido pra `>=20`, que é o que o `engine-requirements.js` já exigia.

### v1.1.1
- **Limite de upload aumentado pra 1GB** — envio de documentos/mídia agora suporta arquivos de até 1GB por padrão (igual ao limite de documento do WhatsApp oficial), configurável via `options.maxContentLength` no socket. Antes, uploads locais (arquivo/buffer) não tinham nenhuma checagem de tamanho consistente; agora a validação vale pra todos os tipos de origem (arquivo, buffer, stream e URL remota), com erro claro (`413`) em vez de falha silenciosa/travamento em arquivos grandes demais.
- **`FATAL_DISCONNECT_REASONS` exportado** — novo array (`loggedOut`, `badSession`, `multideviceMismatch`, `forbidden`) com os motivos de `connection.update` (close) que significam sessão realmente inválida. `connectionReplaced` (440) fica de fora de propósito: só significa que outro socket assumiu no lugar desse, as credenciais continuam válidas. Quem escreve a própria lógica de reconexão pode usar isso pra decidir quando limpar a sessão salva vs. só tentar reconectar — sem essa distinção é fácil acabar apagando um pareamento válido por causa de um 440 e ter que parear tudo de novo. Não muda nenhum comportamento do `makeWASocket` — é só a constante, sem reconexão automática embutida.

### v1.1.0
- Consolida os fixes das v1.0.8/v1.0.9 numa release minor estável: figurinha de avatar (`isAvatar`), waveform (spectral) via ffmpeg em todos os formatos, fixes de pareamento (`getCompanionPlatformId` + `pushName`), anti-ban 405 e `libsignal` via npm (fim do erro de instalação `EALLOWGIT`).

### v1.0.9
- **Fix instalação (`EALLOWGIT`)** — a dependência `libsignal` era referenciada via git (`git+https://github.com/...`), o que quebrava o `npm install` em ambientes que bloqueiam fetch de pacotes git (Pterodactyl, CI, VPS sem git). Agora aponta para a versão publicada no npm (`libsignal@^6.0.0`). Ao atualizar, apague `node_modules` e `package-lock.json` e reinstale.

### v1.0.8
- **Figurinha de Avatar (`isAvatar`)** — envio de figurinha com metadata de avatar do WhatsApp; EXIF injetado direto nos bytes do WebP (RIFF), sem reprocessar a imagem e sem depender de `node-webpmux`
- **Fix waveform (spectral)** — o waveform (ondinhas) do áudio saía como linha reta porque o `audio-decode` não decodifica opus/ogg; agora extrai os samples PCM via `ffmpeg`, funcionando em qualquer formato; gerado para todos os áudios, não só `ptt`
- **Fix conexão / pareamento** — `getCompanionPlatformId` (enum `CompanionWebClientType` correto) no lugar do `getPlatformId` genérico, que causava rejeição de pareamento; `pushName` adicionado ao payload de login
- **Anti-ban 405** — `DisconnectReason.rateLimited` (405) adicionado; handler loga o rate limit para o reconnect esperar antes de tentar de novo

### v1.0.7
- **Fix PTT real** — `ptt: true` converte via `ffmpeg` antes do upload; corrigido bug `Cannot use 'in' operator to search for 'stream'` (caminho do arquivo transcrito era passado como string crua em vez de `{ url }`)
- **Fix 403 / conexão** — `lidDbMigrated` no login agora reflete o estado real das credenciais; companion version usa a versão real do WA; `"forbidden"` mapeado corretamente pra `DisconnectReason.forbidden`
- **Mensagens agendadas** — `MessageScheduler` / `createMessageScheduler` portado de innovatorssoft/baileys
- **PreKey recovery melhorado** — upload de 30 chaves (era 5), delay de 2500ms (era 1000ms), parâmetro `force` pra ignorar `MIN_UPLOAD_INTERVAL` em recuperação de erro
- **Fix groupMetadata → sharedLidPhoneCache** — pares LID↔telefone agora registrados automaticamente ao buscar metadata de grupo
- Guard de pagamento stealth, Bad MAC Handler, getName, getBestWaVersion, resolveLidPhoneFromGroup, WhatsApp Flows

### v1.0.6
- Sistema LID/JID avançado com cache bidirecional (`sharedLidPhoneCache`)
- `lidToJid`, `resolveJid`, `resolveAll`, `normalizeJid`, `validateJid`, `getSenderInfo`
- Suporte a `@username` — `isUsername`, `resolveUsername`
- Botões estendidos (20+ tipos via `nativeFlow`)
- Fix canal newsletter, fix groupStatus audio, `isSystemNotification`

### v1.0.5
- Sticker Pack nativo com animadas e PNG
- Album, Spoiler, ViewOnce V2, Ephemeral, Lottie, Evento
- Native Flow, Carousel, Template Buttons
- AI Rich (makeText, makeCode, makeTable, makeList, sendRich)
- Poll decrypt com `getAggregateVotesInPollMessage`
- MessageBuilder (`Button`, `ButtonV2`, `Carousel`, `AIRich`)

---

<div align="center">

**Supernova/baileys v1.3.5**

Mantido por [itz_d4m0cl3s](https://www.instagram.com/itz_d4m0cl3s/). Baseado no [Baileys](https://github.com/WhiskeySockets/Baileys) (MIT). Veja [Créditos](#créditos).

</div>

---

## Créditos

- **[itz_d4m0cl3s](https://www.instagram.com/itz_d4m0cl3s/)** — criador e mantenedor do Supernova/baileys: chamadas de vídeo, limpeza e auditoria do código, documentação. Instagram: [@itz_d4m0cl3s](https://www.instagram.com/itz_d4m0cl3s/).
- **[WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys)** — biblioteca original (MIT). O aviso de copyright e a licença originais ficam no arquivo `LICENSE`.
- **Dev Gui** — código original adaptado em `payment-detection`, `group-status-detection` e `bad-mac-handler`.

Este projeto não é afiliado ao WhatsApp nem à Meta.
