<div align="center">
<img width="1200" height="475" alt="GHBanner" src="https://github.com/user-attachments/assets/0aa67016-6eaf-458a-adb2-6e31a0763ed6" />
</div>

# NexusResponse - Crisis Coordination System

![NexusResponse](https://img.shields.io/badge/NexusResponse-Emergency%20System-red)
![React](https://img.shields.io/badge/React-19-blue)
![TypeScript](https://img.shields.io/badge/TypeScript-Ready-blue)
![License](https://img.shields.io/badge/License-MIT-yellow)
[![Build with AI](https://img.shields.io/badge/Build%20with%20AI-Google%20Solution%20Challenge%202026-orange?logo=google)](https://hack2skill.com/event/build-with-ai?tab=solutionchallenge2026)

**NexusResponse** is a next-generation crisis coordination and emergency resource management system built for the **Build with AI — Google Solution Challenge 2026**. Powered by the expansive Google ecosystem—including **Google Gemini**, **Vertex AI**, **AI Studio**, and **Google Cloud Platform** (Firebase)—it provides real-time situational awareness, dynamic resource tracking, and automated guest guidance during critical events.

---

## 🌟 Features

- **Real-Time Operations Dashboard:** High-fidelity "Sentinel" UI for monitoring active incidents and facility status.
- **Guest Guide Interface (SafeStay):** Guest-facing portal for SOS features, maps, and dynamic evacuation routes.
- **Resource Inventory Engine:** Syncs floor-wise allocation of essential supplies in real time.
- **Responder Unit Management:** Track deployment of security and emergency personnel.
- **AI-Powered Evacuation Routing:** Uses Google Gemini to calculate safe turn-by-turn routes around hazards.
- **Cloud-Native Real-Time State:** Utilizes Firebase Firestore for low-latency synchronization across clients.

---

## 🏗️ System Architecture

NexusResponse employs a decoupled, real-time cloud architecture leveraging Google Cloud Platform (GCP) and Generative AI. 

```mermaid
graph TD
    %% Client Applications
    subgraph Client_Tier [Client Tier]
        AdminApp["Admin Dashboard<br/>(Sentinel Operations)"]
        GuestApp["Guest Portal<br/>(SafeStay)"]
    end

    %% Cloud Infrastructure
    subgraph Cloud_Infrastructure [GCP & Firebase Infrastructure]
        Auth["Firebase Authentication<br/>(Anonymous & Admin Auth)"]
        Firestore[("Firestore<br/>(Real-Time Database)")]
    end

    %% AI Engine
    subgraph AI_Engine [Generative AI]
        Gemini["Google Gemini API<br/>(Vertex AI)"]
    end

    %% Data flow
    AdminApp <-->|Real-Time State Sync| Firestore
    GuestApp <-->|Real-Time State Sync| Firestore
    
    AdminApp -->|Login/Auth| Auth
    GuestApp -->|Anonymous Auth| Auth
    
    Firestore -->|Contextual Hazard Data| Gemini
    Gemini -->|Dynamic Evacuation Instructions| GuestApp
```

---

## 🧩 Component Tree Hierarchy

The frontend is built using React 19, TypeScript, and Tailwind CSS. The root application handles routing and state, distributing it to specific domain components.

```mermaid
graph TD
    App["App.tsx (Main Entry)"]
    App --> NavigationRail["NavigationRail"]
    App --> TopBar["TopBar"]
    App --> ContentContainer["Main Content Area"]

    ContentContainer --> AdminViews["Admin Views"]
    ContentContainer --> GuestViews["Guest Views"]

    %% Admin Subcomponents
    AdminViews --> AdminIncidents["AdminIncidents"]
    AdminViews --> AdminUnits["AdminUnits"]
    AdminViews --> ResourceInventory["ResourceInventoryDashboard"]
    AdminViews --> AdminLogs["AdminLogs"]
    AdminViews --> MockMapComponent["MockMap"]

    %% Guest Subcomponents
    GuestViews --> GuestCheckIn["GuestCheckIn"]
    GuestViews --> GuestDashboard["GuestDashboard"]
    GuestViews --> GuestFacilityMap["GuestFacilityMap"]
```

---

## 🔥 Crisis Detection Pipeline

When a crisis is triggered, NexusResponse immediately logs the incident and broadcasts it across the entire network, ensuring both operations teams and guests are instantly alerted.

```mermaid
sequenceDiagram
    autonumber
    actor Admin as Sentinel Commander
    participant DB as Firebase Firestore
    participant AI as Gemini API
    actor Guest as SafeStay Guest App

    Admin->>DB: Trigger Incident (e.g. Fire Alert)
    Note over DB: Real-time Snapshot Updated
    DB-->>Guest: Push Notification & UI Alert Override
    Guest->>DB: Request Building Layout & Safe Zones
    DB-->>Guest: Respond with Hazard Coordinates
    Guest->>AI: Send Coordinates for Route Generation
    AI-->>Guest: Return Turn-by-Turn Safe Route
    Note over Guest: Displays Interactive Map & Route
```

---

## 📦 Resource Inventory Management Flow

The system manages resources using a batched synchronization approach, allowing admins to adjust local draft states before committing them to the global real-time database.

```mermaid
stateDiagram-v2
    [*] --> Idle: Fetch Initial Inventory
    Idle --> DraftMode: Admin adjust counters (+/-)
    DraftMode --> DraftMode: Update Local State (UI Progress Bars)
    DraftMode --> Syncing: Click "Save Changes"
    Syncing --> FirebaseFirestore: Batch Commit to DB
    FirebaseFirestore --> Idle: Real-time listener updates all clients
```

---

## 🧠 AI Evacuation Path Generation Flow

The SafeStay portal utilizes Google's Gemini models to understand the physical environment, calculate safe paths, and guide guests.

```mermaid
flowchart TD
    Start([Threat Detected]) --> IdentifyHazard[Identify Hazard Location & Sector]
    IdentifyHazard --> CompileContext[Compile Context: Floors, Stairs, Exits, Safe Zones]
    CompileContext --> SendToGemini{Send Data to Gemini API}
    SendToGemini -->|Processing| AnalyzeRoute[Calculate Path Avoiding Hazard]
    AnalyzeRoute --> ReturnSteps[Return Structured JSON Instructions]
    ReturnSteps --> UpdateUI[Update Guest UI with Directions]
    UpdateUI --> End([Evacuation Prompts Started])
```

---

## 📁 Repository Structure

```mermaid
graph LR
    Root["NEXUS-SMART-RESPONSE/"]
    Root --> Src["src/"]
    Root --> Public["public/"]
    Root --> Configs["Configuration Files"]

    Src --> Components["components/"]
    Src --> Services["services/"]
    Src --> Lib["lib/"]

    Components --> MapComps["MockMap.tsx, GuestFacilityMap.tsx"]
    Services --> Firebase["firebaseService.ts"]
    Services --> AIService["aiService.ts"]
    Lib --> Utils["utils.ts"]
    
    Configs --> Package["package.json"]
    Configs --> Vite["vite.config.ts"]
    Configs --> TSConfig["tsconfig.json"]
```

---

## 🚀 Quick Start

### 1. Requirements

- Node.js (v18 or higher recommended)
- Firebase Project setup (Firestore, Auth)
- Google Gemini API Key

### 2. Installation

```bash
# Clone the repository
git clone https://github.com/Technomaniac143/NEXUS-SMART-RESPONSE.git
cd NEXUS-SMART-RESPONSE

# Install dependencies
npm install
```

### 3. Environment Configuration

Create a `.env.local` file in the root directory:

```env
GEMINI_API_KEY=your_gemini_api_key_here
```

### 4. Run the Application

```bash
npm run dev
```

The application will be available at `http://localhost:3001` (or the port specified by Vite).

---

## 🛠️ Technical Stack

- **Frontend:** React 19, TypeScript, Vite
- **Styling:** Tailwind CSS v4, Framer Motion
- **Backend/State:** Firebase v12 (Firestore, Auth)
- **AI Integration:** Google GenAI SDK (Gemini 2.5 Flash / Pro)
- **Visuals/Charting:** Recharts, React Three Fiber/Drei (3D Components)

---

## 🔒 Privacy & Security

- **Role-Based Access:** Clean separation between Sentinel Admin views and Guest Guide views.
- **Anonymous Guest Auth:** Secure, frictionless check-in via Firebase without storing permanent PII.
- **Real-Time Data Sync:** Encrypted and instantaneous database connections.

---

## 📝 License & Disclaimer

**MIT License**

NexusResponse is an emergency coordination and management tool. While designed for reliability, it should be used to augment, not replace, existing physical emergency infrastructure and professional first responder judgment. 

**Built with ❤️ for a safer, more resilient world**  
🛡️ NexusResponse - Vigilant Watch
