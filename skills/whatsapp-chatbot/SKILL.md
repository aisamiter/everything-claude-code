---
name: whatsapp-chatbot
description: Build agentic WhatsApp chatbots using the Chat SDK WhatsApp adapter. Covers messages, reactions, typing indicators, location sharing, and multi-turn conversations.
origin: ECC
---

# WhatsApp Chatbot with Chat SDK

Patterns and best practices for extending agentic chat bots with WhatsApp using the Chat SDK's native WhatsApp adapter.

## When to Activate

- Building a WhatsApp bot or assistant
- Integrating Claude or other LLMs into WhatsApp
- Handling WhatsApp-specific features (reactions, typing indicators, location, media)
- Migrating an existing chatbot to support WhatsApp alongside other channels
- Building multi-channel agents that include WhatsApp

## Core Concepts

### Adapter Setup

The Chat SDK exposes WhatsApp via a first-class adapter. Wire it in alongside your existing adapters:

```typescript
import { createWhatsAppAdapter } from "ai/whatsapp";
import { createChat } from "ai";

const chat = createChat({
  model: yourModel,
  adapters: {
    whatsapp: createWhatsAppAdapter({
      phoneNumberId: process.env.WHATSAPP_PHONE_NUMBER_ID!,
      accessToken: process.env.WHATSAPP_ACCESS_TOKEN!,
      verifyToken: process.env.WHATSAPP_VERIFY_TOKEN!,
    }),
  },
});
```

### Webhook Handler

WhatsApp delivers messages via webhook. Expose a single route for both the GET verification challenge and POST message events:

```typescript
import { NextRequest, NextResponse } from "next/server";

// GET — Meta webhook verification
export async function GET(req: NextRequest) {
  const { searchParams } = new URL(req.url);
  const mode = searchParams.get("hub.mode");
  const token = searchParams.get("hub.verify_token");
  const challenge = searchParams.get("hub.challenge");

  if (mode === "subscribe" && token === process.env.WHATSAPP_VERIFY_TOKEN) {
    return new Response(challenge, { status: 200 });
  }
  return new Response("Forbidden", { status: 403 });
}

// POST — Inbound messages
export async function POST(req: NextRequest) {
  const body = await req.json();
  await chat.adapters.whatsapp.handleWebhook(body);
  return NextResponse.json({ status: "ok" });
}
```

## Sending Messages

### Text

```typescript
await chat.adapters.whatsapp.sendMessage({
  to: "+15551234567",
  text: "Hello from your AI assistant!",
});
```

### Typing Indicator

Show a typing indicator before sending a response to improve perceived responsiveness:

```typescript
await chat.adapters.whatsapp.sendTyping({ to: phoneNumber });

const response = await generateText({ model, prompt });

await chat.adapters.whatsapp.sendMessage({ to: phoneNumber, text: response.text });
```

### Reactions

React to a message with an emoji to acknowledge receipt or express sentiment:

```typescript
await chat.adapters.whatsapp.sendReaction({
  to: phoneNumber,
  messageId: incomingMessageId,
  emoji: "👍",
});
```

### Location

Share a location pin:

```typescript
await chat.adapters.whatsapp.sendLocation({
  to: phoneNumber,
  latitude: 37.7749,
  longitude: -122.4194,
  name: "San Francisco, CA",
  address: "San Francisco, California, USA",
});
```

### Interactive Buttons

Use quick-reply buttons for structured flows:

```typescript
await chat.adapters.whatsapp.sendInteractive({
  to: phoneNumber,
  type: "button",
  body: { text: "How can I help you today?" },
  action: {
    buttons: [
      { type: "reply", reply: { id: "support", title: "Get Support" } },
      { type: "reply", reply: { id: "status", title: "Check Status" } },
      { type: "reply", reply: { id: "pricing", title: "Pricing" } },
    ],
  },
});
```

## Handling Inbound Messages

Register a message handler on the adapter to process incoming messages:

```typescript
chat.adapters.whatsapp.onMessage(async (message) => {
  const { from, text, type, id } = message;

  // Acknowledge immediately with a reaction
  await chat.adapters.whatsapp.sendReaction({ to: from, messageId: id, emoji: "🤔" });

  // Show typing indicator
  await chat.adapters.whatsapp.sendTyping({ to: from });

  // Generate a response
  const { text: reply } = await generateText({
    model,
    system: "You are a helpful assistant.",
    prompt: text?.body ?? "",
  });

  await chat.adapters.whatsapp.sendMessage({ to: from, text: reply });
});
```

## Multi-Turn Conversations

Persist conversation history keyed by phone number so the agent maintains context across messages:

```typescript
import { generateText, CoreMessage } from "ai";

const sessions = new Map<string, CoreMessage[]>();

chat.adapters.whatsapp.onMessage(async (message) => {
  const { from, text } = message;

  const history: CoreMessage[] = sessions.get(from) ?? [];
  history.push({ role: "user", content: text?.body ?? "" });

  const { text: reply } = await generateText({
    model,
    system: "You are a helpful assistant.",
    messages: history,
  });

  history.push({ role: "assistant", content: reply });
  sessions.set(from, history);

  await chat.adapters.whatsapp.sendMessage({ to: from, text: reply });
});
```

For production, replace the in-memory `Map` with a persistent store (Redis, database) keyed by phone number.

## Agentic Tool Use over WhatsApp

Combine the WhatsApp adapter with `generateText` tool calls for agentic workflows:

```typescript
import { generateText, tool } from "ai";
import { z } from "zod";

const lookupOrder = tool({
  description: "Look up the status of a customer order",
  parameters: z.object({ orderId: z.string() }),
  execute: async ({ orderId }) => {
    const order = await db.orders.findById(orderId);
    return order ?? { error: "Order not found" };
  },
});

chat.adapters.whatsapp.onMessage(async (message) => {
  const { from, text } = message;

  await chat.adapters.whatsapp.sendTyping({ to: from });

  const { text: reply } = await generateText({
    model,
    tools: { lookupOrder },
    maxSteps: 5,
    system: "You are a customer support agent. Use tools to answer questions.",
    prompt: text?.body ?? "",
  });

  await chat.adapters.whatsapp.sendMessage({ to: from, text: reply });
});
```

## Environment Variables

```bash
WHATSAPP_PHONE_NUMBER_ID=   # From Meta Developer Console > App > WhatsApp > Phone Numbers
WHATSAPP_ACCESS_TOKEN=      # System user access token (permanent, not temporary)
WHATSAPP_VERIFY_TOKEN=      # Any secret string you choose for webhook verification
```

## Best Practices

- **Always acknowledge fast**: Send a typing indicator or reaction within ~1 second; WhatsApp users expect immediate feedback.
- **Persist sessions**: Use Redis or a database for conversation history — in-memory state is lost on restart.
- **Validate webhook signatures**: Verify `X-Hub-Signature-256` on every POST to prevent spoofed events.
- **Handle opt-outs**: Respect STOP messages; remove the number from your active sessions and do not message again.
- **Rate limits**: The WhatsApp Business API enforces per-number rate limits; queue outbound messages and back off on 429 responses.
- **Message templates**: For initiating conversations (outside the 24-hour window), use pre-approved message templates rather than freeform text.
- **Error handling**: Wrap all adapter calls in try/catch and log failures — delivery errors are common (number not on WhatsApp, blocked, etc.).

## Checklist

- [ ] `WHATSAPP_PHONE_NUMBER_ID`, `WHATSAPP_ACCESS_TOKEN`, `WHATSAPP_VERIFY_TOKEN` set in environment
- [ ] Webhook registered in Meta Developer Console pointing to your `/api/whatsapp` route
- [ ] Webhook signature verification implemented
- [ ] Typing indicator sent before each response
- [ ] Conversation history persisted to durable storage
- [ ] Opt-out / STOP handling implemented
- [ ] Rate-limit backoff on outbound messages
- [ ] Message templates used for bot-initiated conversations
