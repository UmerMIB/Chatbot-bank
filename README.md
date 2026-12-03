# Chatbot Bank (Dialogflow Agents & Fulfillment Collection)

[![Dialogflow](https://img.shields.io/badge/NLP-Google%20Dialogflow-FF9800.svg)](https://cloud.google.com/dialogflow)
[![Node.js](https://img.shields.io/badge/Runtime-Node.js%20%2B%20Express-339933.svg?logo=node.js)](https://nodejs.org/)
[![MongoDB](https://img.shields.io/badge/Database-MongoDB%20(Mongoose)-47A248.svg?logo=mongodb)](https://www.mongodb.com/)
[![Firebase](https://img.shields.io/badge/Cloud-Firebase%20Functions-FFCA28.svg?logo=firebase)](https://firebase.google.com/)

A collection of **Google Dialogflow** conversational AI agents, webhook fulfillment servers, Firebase Cloud Functions, and React chat interfaces spanning **University Assistant (`Uni-assistant`)**, **Hotel Booking (`Hotel-booking-agent`)**, **Calculation Assistant**, and **Weather Bot (`Whether-bot-dialogflow`)**.

---

## Table of Contents

- [Project Context](#project-context)
- [Included Agents & Servers](#included-agents--servers)
- [Architecture](#architecture)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
- [Engineering Notes](#engineering-notes)

---

## Project Context

**Chatbot Bank** consolidates multiple Dialogflow ES/API v1 & v2 chatbot prototypes built across Firebase Cloud Functions, Express + Mongoose webhooks, and React web frontends—demonstrating intent detection, entity extraction, webhook persistence in MongoDB, and custom web-chat UI integration.

---

## Included Agents & Servers

| Folder | Description |
| --- | --- |
| **`Uni-assistant/`** | Full-stack **React + Express** university chatbot (`uni-assistant-b9wr`) using the Dialogflow v2 `SessionsClient` (`/get-response`), `dialogflow-fulfillment` Cards/Suggestions, and a custom web interface (`src/`) |
| **`Hotel-booking-agent/`** | Dialogflow hotel-booking agent exports (`Hotel-booking-agent-V1-api`, `Hotel-booking-agent-V2-api`) |
| **`hotel-booking-agent-express-server-mongodB/`** | Express + `dialogflow-fulfillment` `/webhook` server persisting `Hotel_booking` intent parameters (`name`, `persons`, `roomType`, `email`) into **MongoDB** via Mongoose (`model/post.js`) |
| **`Calculation-Assistant/`** | Dialogflow calculation bot (`Calc-bot-dialogflow`) with both `with-fulfillment-library` and `without-fulfillment-library` Firebase Cloud Functions implementations |
| **`Whether-bot-dialogflow/`** | Node.js / TypeScript Dialogflow weather bot fulfillment service |

---

## Architecture

```mermaid
flowchart LR
    User["User (Web UI / Dialogflow Messenger)"] -->|Query| DF["Google Dialogflow Agent"]
    ReactUI["Uni-assistant React UI"] -->|GET /get-response| ExpressUni["Express SessionsClient Server"]
    ExpressUni <--> DF
    DF -->|POST /webhook| Fulfillment["Webhook Fulfillment\n(Firebase Functions / Express + Mongoose)"]
    Fulfillment <--> Mongo[("MongoDB")]
```

---

## Project Structure

```text
Chatbot-bank/
├── Calculation-Assistant/
│   ├── Calc-bot-dialogflow/
│   ├── with-fulfillment-library/
│   └── without-fulfillment-library/
├── Hotel-booking-agent/
│   ├── Hotel-booking-agent-V1-api/
│   └── Hotel-booking-agent-V2-api/
├── hotel-booking-agent-express-server-mongodB/
│   ├── index.js
│   ├── mongoose.js
│   └── model/post.js
├── Uni-assistant/
│   ├── server.js
│   ├── src/
│   └── keys/
└── Whether-bot-dialogflow/
```

---

## Getting Started

Each sub-project runs independently. For `Uni-assistant`:

```bash
cd Uni-assistant
npm install
# Add your Dialogflow service account JSON at keys/serviceKeys.json
node server.js
```

For the MongoDB hotel booking webhook:

```bash
cd hotel-booking-agent-express-server-mongodB
npm install
# Configure MongoDB connection in mongoose.js
node index.js
```

---

## Engineering Notes

- **Credential Hygiene**: Keep service account keys (`keys/serviceKeys.json`), `.env` files, and database URIs in `mongoose.js` out of public commits and use environment variables in production.
- **Webhook Bug Note**: In `hotel-booking-agent-express-server-mongodB/index.js`, the instantiated `WebhookClient` variable is named `_agent` while the switch handler references `agent`—align the variable name before running the `/webhook` route.
