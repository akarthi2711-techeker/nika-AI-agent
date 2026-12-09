# Nika AI — WhatsApp General-Purpose AI Assistant

**Nika AI** is a WhatsApp-based conversational AI assistant built with **n8n**, **Meta WhatsApp Cloud API**, **Cloudflare Tunnel**, and **Amazon Bedrock (Amazon Nova Lite)** running in **AWS Mumbai (`ap-south-1`)**.

Users message Nika AI directly on WhatsApp and receive intelligent, context-aware answers on general knowledge, education, programming, cloud computing, and cybersecurity—including natural follow-up conversations powered by per-user conversation memory.

![Nika AI WhatsApp Demo](images/nika-whatsapp-demo.png)

---

## Key Features

- **Natural WhatsApp Conversations:** Automatically receives and replies to incoming WhatsApp text messages via Meta Cloud API (`v25.0`).
- **Powered by Amazon Bedrock (Nova Lite):** Fast, cost-effective AI responses in `ap-south-1` (Mumbai) using `apac.amazon.nova-lite-v1:0`.
- **Context-Aware Follow-Up Memory:** Uses n8n's `Simple Memory` keyed by each user's WhatsApp ID (`senderId`) so follow-up questions remember earlier messages.
- **Fast Webhook Acknowledgment:** Immediately replies `200 OK` to Meta before invoking Bedrock, preventing Meta webhook timeouts and duplicate retries.
- **Message Validation & Deduplication:** Safely ignores WhatsApp status updates (`sent`, `delivered`, `read`) and non-text events, and deduplicates `messageId` values across executions.
- **WhatsApp-Safe Formatting & Fallback Handling:** Truncates overly long responses under WhatsApp's character limit and returns a polite fallback message if an upstream AI call fails.
- **Cost-Controlled Local Runtime:** Runs n8n locally in Docker behind a Cloudflare HTTPS Tunnel—only **AWS IAM** and **Amazon Bedrock** are used in AWS (no EC2, RDS, Lambda, NAT Gateway, or Load Balancer).

---

## Architecture

```text
WhatsApp User
      │
      ▼  (Incoming WhatsApp message)
Meta WhatsApp Cloud API
      │
      ▼  (HTTPS GET verification / POST webhook)
Cloudflare Tunnel (HTTP/2 → http://localhost:5678)
      │
      ▼
Local n8n (Docker: nika-ai-n8n)
      ├─ GET  ─► Verify Token ─► 200 (hub.challenge) / 403 (Forbidden)
      └─ POST ─► Respond 200 OK immediately to Meta
                    │
                    ▼
             Extract & Validate Text Message
                    │
                    ▼
             Deduplicate by messageId
                    │
                    ▼
             AI Agent ◄── Simple Memory (per senderId)
                │
                ▼
             Amazon Bedrock (Amazon Nova Lite, ap-south-1)
                │
                ▼
             Format Reply (<= 3800 chars)
                │
                ▼
             HTTP Request POST ──► Meta Graph API ──► WhatsApp User
```

---

## n8n Workflow Overview

The importable workflow in [`nika-whatsapp-bedrock-workflow.json`](nika-whatsapp-bedrock-workflow.json) implements the complete end-to-end pipeline:

![Nika AI n8n Workflow](images/nika-n8n-workflow.png)

1. **WhatsApp Webhook (`Webhook`):** Listens on `/webhook/nika-whatsapp` for both `GET` (Meta verification) and `POST` (incoming WhatsApp events).
2. **Verification Branch (`Verify Webhook Request`):** Validates `hub.mode === "subscribe"` and `hub.verify_token`, returning `hub.challenge` with HTTP `200` (or `403 Forbidden` on mismatch).
3. **Immediate Receipt (`Acknowledge Webhook (200)`):** Sends HTTP `200` back to Meta right away while forwarding the payload downstream.
4. **Extraction & Filtering (`Extract & Validate Message` + `Is Valid Text Message?`):** Extracts `senderId`, `senderName`, `messageText`, and `messageId`; ignores delivery/read receipts and unsupported message types.
5. **Deduplication (`Deduplicate Message ID`):** Uses `Remove Duplicates` across executions on `messageId` so retries never trigger duplicate replies.
6. **AI & Memory (`Nika AI Agent` + `AWS Bedrock Chat Model` + `Conversation Memory`):** Sends the user's message, system prompt, and recent conversation history (`contextWindowLength: 6`) to Amazon Nova Lite.
7. **Response Formatting & Delivery (`Format WhatsApp Reply` + `Send WhatsApp Reply`):** Safely caps reply length for WhatsApp, handles empty/error outputs gracefully, and posts back via Meta Graph API (`v25.0`).

---

## Tech Stack

| Component | Technology | Purpose |
|---|---|---|
| Messaging UI | WhatsApp | End-user chat interface |
| Messaging API | Meta WhatsApp Cloud API (`v25.0`) | Receive and send WhatsApp messages |
| Workflow Engine | n8n Community Edition (Docker) | Webhook handling, AI orchestration, and memory |
| Public HTTPS Tunnel | Cloudflare Tunnel (`cloudflared`) | Exposes local n8n over HTTPS without port forwarding |
| AI Platform | Amazon Bedrock (`ap-south-1`) | Serverless foundation model inference |
| Foundation Model | Amazon Nova Lite | General-purpose reasoning and conversation |
| Access Control | AWS IAM | Least-privilege credentials for Bedrock only |

---

## Project Structure

```text
.
├── .env.example                         # Environment variable template (copy to .env)
├── .gitignore                           # Excludes .env, logs, and OS/IDE files
├── compose.yaml                         # Docker Compose definition for n8n
├── nika-whatsapp-bedrock-workflow.json  # Sanitized, import-ready n8n workflow
├── README.md                            # Project documentation & setup guide
└── images/
    ├── aws-iam-policy.png               # Minimal AWS IAM policy for Amazon Bedrock
    ├── nika-n8n-workflow.png            # Published n8n workflow execution view
    └── nika-whatsapp-demo.png           # Live WhatsApp conversation with Nika AI
```

---

## Quick Setup Guide

### 1. Prerequisites
- **Docker Desktop** installed and running
- **Cloudflare Tunnel (`cloudflared`)** installed
- **Meta for Developers** account with a WhatsApp Business app
- **AWS Account** with Amazon Bedrock access in **Asia Pacific (Mumbai) `ap-south-1`**

### 2. Start Cloudflare Tunnel
Open a terminal and start a Quick Tunnel using `--protocol http2` (more stable than UDP QUIC on residential/mobile Wi-Fi):

```powershell
cloudflared tunnel --protocol http2 --url http://localhost:5678
```

Copy the generated `https://....trycloudflare.com` URL and keep this terminal window running.

### 3. Configure `.env` & Launch n8n
Copy `.env.example` to `.env` and set your tunnel URL:

```env
COMPOSE_PROJECT_NAME=nikaai
WEBHOOK_URL=https://your-tunnel-subdomain.trycloudflare.com/
```

Start the n8n container:

```powershell
docker compose up -d
```

Verify n8n is running and open **`http://localhost:5678`** in your browser:

```powershell
docker exec nika-ai-n8n wget -qO- http://localhost:5678/healthz
```

### 4. Configure AWS IAM & Bedrock (`ap-south-1`)
1. In **AWS Console → IAM → Users**, create an IAM user (e.g., `nika-ai-bedrock`) with programmatic access keys and attach a minimal inline policy:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "NikaBedrockInference",
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel",
        "bedrock:InvokeModelWithResponseStream",
        "bedrock:ListFoundationModels",
        "bedrock:ListInferenceProfiles"
      ],
      "Resource": "*"
    }
  ]
}
```

![AWS IAM Policy](images/aws-iam-policy.png)

2. Switch AWS Console to **Asia Pacific (Mumbai) `ap-south-1`**, open **Amazon Bedrock → Playgrounds → Chat**, and verify **Amazon Nova Lite** responds.
3. In n8n (**Credentials → Create Credential → `AWS (IAM)`**), set Region to `ap-south-1`, enter your IAM **Access Key ID** and **Secret Access Key**, and save as **`Nika AWS Bedrock (Mumbai)`**.

### 5. Import & Configure the n8n Workflow
1. In n8n (`http://localhost:5678`), click **Workflows → Import from File** and select [`nika-whatsapp-bedrock-workflow.json`](nika-whatsapp-bedrock-workflow.json).
2. Create a **Bearer Auth** credential (**Credentials → Generic → Bearer Auth**) using your Meta Temporary Access Token from **Meta App Dashboard → Step 1. Try it out → Generate token**, and save as **`Meta WhatsApp Token`**.
3. Open **Send WhatsApp Reply** (`HTTP Request`) and replace `YOUR_PHONE_NUMBER_ID` in the URL with your Meta **Phone Number ID**:
   ```text
   https://graph.facebook.com/v25.0/<YOUR_PHONE_NUMBER_ID>/messages
   ```
4. Ensure **AWS Bedrock Chat Model** is linked to **`Nika AWS Bedrock (Mumbai)`** and **Send WhatsApp Reply** is linked to **`Meta WhatsApp Token`**.
5. Press **`Ctrl + S`** and click **Publish**.

### 6. Connect Meta WhatsApp Webhook
1. In **Meta Developer Dashboard → Connect on WhatsApp → Step 2. Production setup → Configure Webhooks**:
   - **Callback URL:** `https://your-tunnel-subdomain.trycloudflare.com/webhook/nika-whatsapp`
   - **Verify token:** `nika_verify_token_2026` *(must match the `Verify Webhook Request` node)*
   - Click **Verify and save**.
2. Under **Webhook fields**, make sure **`messages`** is **Subscribed**.
3. *(If Meta's dashboard `Test` button triggers n8n but real phone messages do not arrive)* subscribe your WABA to your app once via Graph API:
   ```http
   POST https://graph.facebook.com/v25.0/<YOUR_WABA_ID>/subscribed_apps
   Authorization: Bearer <YOUR_META_ACCESS_TOKEN>
   ```

---

## Troubleshooting

| Issue | Likely Cause | Fix |
|---|---|---|
| **WhatsApp stops replying after 24 hours** | Meta Temporary Access Token expired | Generate a new token in Meta Dashboard and update **`Meta WhatsApp Token`** in n8n Credentials. |
| **Meta webhook verification fails (`403`)** | Verify token mismatch or workflow not published | Confirm `hub.verify_token` matches `nika_verify_token_2026` and click **Publish** in n8n. |
| **No events arrive after laptop restart** | Cloudflare Quick Tunnel URL changed | Update `WEBHOOK_URL` in `.env`, run `docker compose up -d`, and re-verify the new URL in Meta. |
| **Bedrock returns `403 Forbidden`** | Missing IAM permissions or wrong region | Confirm IAM policy includes `ListFoundationModels`, `ListInferenceProfiles`, and `InvokeModel*` in `ap-south-1`. |
| **Meta `Test` works, phone messages don't** | WABA not subscribed to the Meta App | Call `POST /v25.0/<WABA_ID>/subscribed_apps` with your access token (`{"success": true}`). |

---

## Security Practices

- Never commit `.env`, API tokens, AWS access keys, or screenshots containing live credentials.
- Store Meta tokens and AWS keys inside n8n's encrypted **Credentials** manager.
- Use least-privilege IAM permissions restricted strictly to Amazon Bedrock actions.

---

## Roadmap

- **Always-On Cloud Deployment:** Host n8n on a lightweight cloud server with a permanent HTTPS domain so Nika AI runs 24/7 independent of a local laptop.
- **Production WhatsApp Setup:** Switch from Meta's 24-hour temporary token and test number to a permanent System User token and dedicated business phone number.
- **Personal Finance Assistant (Phase 2):** Expense tracking, categorization, and optional document storage in Amazon S3.
