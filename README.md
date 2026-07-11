<p align="left">
  <img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=30&duration=1500&pause=5000&color=8B7CFF&center=false&vCenter=true&width=1200&height=80&lines=Native+Android+Developer" alt="Typing Banner" width="100%" />
</p>

<p align="left">
  <a href="mailto:muhammadmohsinxv@gmail.com">
    <img src="https://img.shields.io/badge/EMAIL-muhammadmohsinxv%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" />
  </a>
  <a href="https://www.linkedin.com/in/mohsin-saeed-xv">
    <img src="https://img.shields.io/badge/LINKEDIN-MOHSIN__SAEED__XV-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
</p>

---

## What I Do
I build Android apps using Jetpack Compose. This includes reactive UI, app state management, and type-safe navigation.

<p align="left">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=for-the-badge&logo=android&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Dagger_Hilt-808080?style=for-the-badge&logo=android&logoColor=white" alt="Dagger Hilt" />
  <img src="https://img.shields.io/badge/Room_DB-4285F4?style=for-the-badge&logo=sqlite&logoColor=white" alt="Room DB" />
</p>

### Main Skills

* <p align="left"><img src="https://img.shields.io/badge/Architecture-MVVM%20%2F%20Clean-339933?style=for-the-badge" alt="Architecture" /></p>
  I build apps with clear separation between UI, domain, and data layers, so the code stays easy to maintain and test.

* <p align="left"><img src="https://img.shields.io/badge/State-StateFlow%20%2F%20ViewModels-339933?style=for-the-badge" alt="State Flow" /></p>
  I manage UI state with flows so Compose screens update smoothly and predictably.

* <p align="left"><img src="https://img.shields.io/badge/Navigation-Type--Safe%20NavHost-339933?style=for-the-badge" alt="Navigation" /></p>
  I set up type-safe navigation graphs and pass data between screens using Compose Navigation.

* <p align="left"><img src="https://img.shields.io/badge/Maps-OpenStreetMap%20%7C%20MapLibre-339933?style=for-the-badge&logo=openstreetmap&logoColor=white" alt="Maps" /></p>
  I add maps, location tracking, and custom map layers to mobile apps.

* <p align="left"><img src="https://img.shields.io/badge/AI-Custom%20LLM%20Tools-339933?style=for-the-badge&logo=openai&logoColor=white" alt="AI Integration" /></p>
  I connect mobile apps to LLM APIs for smart features like real-time evaluation and intelligent tools.

---

## Featured Projects

### Cargo Connect
A logistics and freight-tracking app for real-time shipment monitoring.
* **Frontend:** Android app built with **Kotlin**, **Jetpack Compose**, and **OpenStreetMap** for map views and route tracking.
* **Backend:** Talks to an **ASP.NET Core** API through **Retrofit**, backed by **Microsoft SQL Server**.

### HS-Terrain
An open-source **Unity procedural generation engine** for real-time terrain.
* Written in **C#**, it generates large randomized 3D landscapes efficiently.
* Focused on clean math, optimized mesh structure, and efficient geometry.

---

## Beyond the Frontend
I can also build backend infrastructure: designing databases and building secure REST APIs to power my apps.

<p align="left">
  <img src="https://img.shields.io/badge/.NET_Core-512BD4?style=for-the-badge&logo=.net&logoColor=white" alt=".NET Core" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="MS SQL" />
</p>

## Tools & Environment
<p align="left">
  <img src="https://img.shields.io/badge/Android_Studio-1F8A4C?style=for-the-badge&logo=android-studio&logoColor=white" alt="Android Studio" />
  <img src="https://img.shields.io/badge/Visual_Studio-5C2D91?style=for-the-badge&logo=visual-studio&logoColor=white" alt="Visual Studio" />
  <img src="https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visual-studio-code&logoColor=white" alt="VS Code" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes" />
</p>

---

```mermaid
graph TD
    subgraph Presentation [Presentation Layer]
        UI[Compose UI Layouts]
        VM[ViewModels / UI State]
    end

    subgraph Domain [Domain Layer]
        UC[Use Cases / Business Logic]
        M[Domain Models & Entities]
        REPI[Repository Interfaces]
    end

    subgraph Data [Data Layer]
        REP[Repository Implementations]
        Room[(Room Local Cache)]
        API[Retrofit Remote API Client]
    end

    subgraph Backend [External Infrastructure]
        NET[.NET Core Web API]
        DB[(Postgres / MS SQL)]
    end

    UI <--> VM
    VM --> UC
    UC --> M
    UC --> REPI
    
    REP --> REPI
    REP <--> Room
    REP <--> API
    
    API <--> NET
    NET <--> DB

    %% Component Styles
    classDef layer fill:#080808,stroke:#339933,stroke-width:2px,color:#FFFFFF;
    classDef infra fill:#151515,stroke:#555,stroke-width:1px,color:#888;
    
    class UI,VM,UC,M,REPI,REP,Room,API layer;
    class NET,DB infra;

    %% Subgraph Container Transparent Overrides
    style Presentation fill:none,stroke:#339933,stroke-width:1px;
    style Domain fill:none,stroke:#339933,stroke-width:1px;
    style Data fill:none,stroke:#339933,stroke-width:1px;
    style Backend fill:none,stroke:#555,stroke-width:1px;
```
