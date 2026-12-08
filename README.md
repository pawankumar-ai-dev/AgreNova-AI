# 🌾 AgreNova AI
### The Multimodal AI Layer for Indian Agriculture

[![Live Website](https://img.shields.io/badge/Website-Live-brightgreen?style=flat-square)](https://agrenovaai.in)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Google Gemini](https://img.shields.io/badge/Google%20Gemini-AI-4285F4?style=flat-square&logo=googlegemini&logoColor=white)

**Making agricultural intelligence accessible through voice, vision, and localized AI.**

AgreNova AI is building a multilingual, voice-first and vision-enabled AI platform designed for the realities of Indian agriculture.

By combining multimodal AI, conversational voice interfaces, and computer vision, AgreNova aims to make agricultural knowledge more accessible to farmers — regardless of their language, technical literacy, or digital experience.

🌐 **Website:** https://agrenovaai.in

---

## 🚀 The Problem We're Solving

Agricultural information is often fragmented, difficult to access, and presented through text-heavy digital platforms.

For millions of Indian farmers, language barriers, limited digital literacy, and inconsistent access to reliable agricultural guidance create significant challenges.

**AgreNova AI is designed around a simpler interaction model:**

- 🎙️ Speak naturally in your preferred language.
- 📸 Show a photograph of an affected crop.
- 🧠 Receive AI-assisted agricultural insights.
- 🌦️ Access relevant weather and agricultural information.

Our goal is to reduce the gap between advanced AI capabilities and the everyday needs of Indian farmers.

---

## ✨ Core Capabilities

### 🎙️ Voice-First Multilingual AI

A conversational interface that allows farmers to ask agricultural questions using natural voice input rather than navigating complex text-based applications.

### 👁️ AI-Powered Crop Diagnostics

Upload crop and leaf images for AI-assisted identification of potential diseases, pest damage, and visible crop-health issues, along with contextual guidance.

### 🌦️ Agricultural Intelligence

Access weather-related information and actionable agricultural insights to support informed farming decisions.

### 🌐 Built for India's Linguistic Diversity

Designed to support interactions across 10+ regional languages, making agricultural AI more accessible to diverse farming communities.

### ⚡ Edge AI Research & Optimization

Exploring ARM-based edge computing capabilities through the `edge_arm/` module, with a focus on efficient AI execution and future low-connectivity deployment scenarios.

---

## 🧠 Technology & Architecture

AgreNova combines modern web technologies with Google's multimodal AI ecosystem.

| Layer | Technology |
|---|---|
| Frontend | TypeScript, Vite |
| Application Backend | Node.js / TypeScript |
| AI Engine | Google Gemini Multimodal API |
| Image Intelligence | Gemini Vision Capabilities |
| Voice Interaction | Voice Input & Multilingual AI |
| Cloud Infrastructure | Google Cloud Run |
| Edge Development | ARM-based modules (`edge_arm/`) |

### System Architecture

```text
              FARMER
                 |
                 v
        VOICE / IMAGE / TEXT
                 |
                 v
           AGRENOVA AI
         APPLICATION LAYER
                 |
                 v
         AI ORCHESTRATION
                 |
          +------+------+
          |             |
          v             v
       GEMINI        IMAGE
      AI ENGINE     ANALYSIS
          |             |
          +------+------+
                 |
                 v
       AGRICULTURAL INSIGHTS
                 |
                 v
        VOICE / TEXT RESPONSE
```

*Note: This diagram represents the conceptual application workflow. Individual capabilities depend on configured integrations and network availability.*

---

## 🏗️ Project Structure

```text
AgreNova-AI/
│
├── src/                  # Application source code
├── server.ts             # Backend server
├── edge_arm/             # ARM edge development modules
├── public/               # Static assets
├── .env.example          # Environment configuration template
├── package.json          # Dependencies and scripts
└── README.md             # Project documentation
```

---

## 🛠️ Getting Started

### Prerequisites

- Node.js (LTS)
- npm
- Google Gemini API key

### 1. Clone the Repository

```bash
git clone https://github.com/pk9356786-spec/AgreNova-AI.git
cd AgreNova-AI
```

### 2. Install Dependencies

```bash
npm install
```

### 3. Configure Environment Variables

Create a `.env` file using the example configuration:

```bash
cp .env.example .env
```

Add your Gemini API credentials:

```env
GEMINI_API_KEY=your_gemini_api_key
```

Keep API credentials secure. Never expose private keys in frontend code or commit them to version control.

### 4. Run the Development Server

```bash
npm run dev
```

Open the local application using the URL displayed in your terminal.

---

## 🛣️ Development Roadmap

AgreNova AI is under active development.

| Area | Development Direction |
|---|---|
| Multilingual AI | Expand regional language capabilities |
| Crop Intelligence | Improve diagnostic reliability |
| Voice Experience | Enhance natural conversational interactions |
| Agricultural Data | Strengthen weather and local information integrations |
| Edge AI | Explore ARM-based deployment and optimization |
| Farmer Validation | Test workflows and guidance with real-world users |

---

## 🌱 Our Vision

We believe the next generation of agricultural technology should not require farmers to adapt to complicated digital systems.

Instead, technology should adapt to farmers.

AgreNova AI aims to bring multimodal artificial intelligence closer to the agricultural communities that need it most.

**Built for Indian agriculture. Designed for accessibility. Powered by AI.**

---

<div align="center">

### 🌾 AgreNova AI

**Engineering accessible AI for the future of agriculture.**

[Website](https://agrenovaai.in) · [GitHub Repository](https://github.com/pk9356786-spec/AgreNova-AI)

*Built with ❤️ for Indian Agriculture.*

</div> 
