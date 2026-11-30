<div align="center">

# MarriyamCare AI Voice Assistant

**A real-time, human-like voice assistant for skincare consultation and product recommendations**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Site-d9778f?style=for-the-badge)](https://red-field-00d826310.8.azurestaticapps.net/)
![Vapi](https://img.shields.io/badge/Vapi-Voice%20AI-6c47ff?style=for-the-badge)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Azure](https://img.shields.io/badge/Azure-Static%20Web%20Apps-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white)

![MarriyamCare Screenshot](screenshot.png)

</div>

---

## Overview

**MarriyamCare AI Voice Assistant** is a browser-based conversational voice agent that lets customers speak naturally with *Marriyam*, an AI skincare consultant. The assistant identifies the customer's skin type and concerns, recommends suitable products with pricing, and suggests a personalized skincare routine through a low-latency, human-like voice conversation.

The project is built with **Vapi** for real-time voice AI and deployed on **Azure Static Web Apps** with a CI/CD pipeline powered by **GitHub Actions**.

**Live Application:** [red-field-00d826310.8.azurestaticapps.net](https://red-field-00d826310.8.azurestaticapps.net/)

---

## Key Features

- **Real-time voice conversation**: natural two-way speech with sub-second response times
- **Human-like interaction**: supports interruptions, natural pauses, and conversational turn-taking
- **Personalized recommendations**: product suggestions based on skin type and concerns
- **Live transcript**: real-time display of the conversation for both user and assistant
- **Voice-reactive UI**: animated visual indicator that responds to the assistant's voice volume
- **Call controls**: start, end, and mute functionality
- **Product catalog**: sidebar showing featured products with pricing
- **Responsive design**: optimized for desktop and mobile devices

---

## Architecture

```
┌──────────────────┐        WebRTC         ┌───────────────────────────────┐
│     Browser      │ ────────────────────▶ │           Vapi Cloud          │
│                  │                       │                               │
│  HTML / CSS / JS │                       │  1. Speech-to-Text            │
│  @vapi-ai/web    │                       │  2. LLM (assistant prompt)    │
│                  │ ◀──────────────────── │  3. Text-to-Speech            │
└──────────────────┘   Audio + Events      └───────────────────────────────┘
         ▲
         │  Hosted on Azure Static Web Apps (deployed via GitHub Actions)
```

**Flow:**
1. The user starts a call, and the `@vapi-ai/web` SDK opens a real-time audio connection to Vapi.
2. The user's speech is streamed and transcribed into text.
3. The language model generates a response based on the assistant's system prompt and product knowledge.
4. The response is synthesized into natural speech and streamed back to the browser.
5. SDK events (transcripts, speech status, volume levels) update the UI in real time.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (ES Modules) |
| Voice AI | [Vapi](https://vapi.ai) via `@vapi-ai/web` SDK |
| Hosting | Azure Static Web Apps |
| CI/CD | GitHub Actions |

---

## Project Structure

```
marriyamcare-voice-assistant/
├── .github/
│   └── workflows/         # Azure Static Web Apps CI/CD workflow
├── index.html             # Application layout
├── style.css              # Styling, animations, responsive design
├── app.js                 # Vapi SDK integration, call logic, UI updates
├── config.js              # Vapi public key and assistant ID
├── screenshot.jpg         # Application preview
└── README.md
```

---

## Getting Started

### Prerequisites

- A [Vapi](https://dashboard.vapi.ai) account
- Python 3 (or any static file server)
- A modern browser with microphone access (Chrome recommended)

### Installation

**1. Clone the repository**
```bash
git clone https://github.com/marriyamjamil/marriyamcare-voice-assistant.git
cd marriyamcare-voice-assistant
```

**2. Configure the Vapi assistant**
- Create an assistant in the [Vapi Dashboard](https://dashboard.vapi.ai)
- Add the system prompt that defines the assistant's persona and product knowledge
- Copy your **Public Key** and **Assistant ID**

**3. Add your credentials to `config.js`**
```js
export const VAPI_PUBLIC_KEY = "your-public-key";
export const VAPI_ASSISTANT_ID = "your-assistant-id";
```

**4. Run the application locally**
```bash
python -m http.server 5500
```

Open **http://localhost:5500** in your browser and click the microphone button to start a conversation.

> **Note:** Browsers allow microphone access only on `localhost` or HTTPS, so open the app through a local server rather than directly from the file system.

---

## Deployment

The application is deployed on **Azure Static Web Apps**. A GitHub Actions workflow builds and deploys the site automatically on every push to the `main` branch.

To deploy your own instance:
1. Fork this repository.
2. In the Azure Portal, create a **Static Web App** and connect it to your fork.
3. Set the **App location** to `/` and leave the API and output locations empty.
4. Azure adds the deployment workflow to your repository automatically.

---

## Security

- Only the Vapi **Public Key** is used on the client side; it is designed for browser use.
- The Vapi **Private Key** is never included in this repository.
- It is recommended to restrict the public key to the deployed domain in the Vapi dashboard to prevent unauthorized usage.

---

## Example Prompts

- "I have oily skin and frequent breakouts. What do you recommend?"
- "Which serum is best for dark spots?"
- "Can you suggest a simple routine for beginners?"
- "What does the Glow Essentials Kit include, and how much does it cost?"

---

## Roadmap

- [ ] Voice-based order placement
- [ ] Integration with a product database and inventory API
- [ ] Multilingual support (Urdu)
- [ ] Conversation history and analytics
- [ ] Appointment booking with skincare specialists

---

## Disclaimer

This assistant provides general skincare guidance only and is not a substitute for professional medical advice. Users with skin conditions should consult a certified dermatologist.

---

## Author

**Marriyam Jamil**

[![GitHub](https://img.shields.io/badge/GitHub-marriyamjamil-181717?style=flat&logo=github)](https://github.com/marriyamjamil)

---

<div align="center">

If you found this project useful, consider giving it a ⭐

</div>
