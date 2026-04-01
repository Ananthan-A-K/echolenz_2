# 🏙️ EcolenZ: Urban Resilience Simulator

[![Next.js](https://img.shields.io/badge/Framework-Next.js-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![React](https://img.shields.io/badge/Library-React-61DAFB?style=for-the-badge&logo=react)](https://reactjs.org/)
[![Zustand](https://img.shields.io/badge/State-Zustand-443E38?style=for-the-badge&logo=zustand)](https://zustand-demo.pmnd.rs/)
[![Leaflet](https://img.shields.io/badge/Map-Leaflet-199900?style=for-the-badge&logo=leaflet)](https://leafletjs.com/)

**EcolenZ** is a state-of-the-art urban resilience simulation platform designed to model and analyze the propagation of interconnected hazards, specifically **floods and power blackouts**, within modern city infrastructures. It allows urban planners and emergency responders to test various intervention strategies in real-time.

---

## 🌟 Key Features

### 🖥️ Command Center Dashboard
*   **Real-time Metrics**: Monitor flood levels, blackout status, grid fragility, and overall service levels.
*   **Dynamic Simulation**: Observe hazard propagation hour-by-hour with a high-fidelity simulation engine.
*   **Scenario Management**: Select from pre-defined urban stress tests or create custom disaster profiles.

### 🗺️ Interactive GIS Mapping
*   **Hazard Visualization**: Real-time visualization of flooded nodes, power outages, and compound failures.
*   **Geospatial Analysis**: Built on Leaflet for smooth zooming, panning, and precise node interaction.
*   **Node States**: Visual indicators for Normal, Flood Watch, Flooded, Blackout, and Compound Failure states.

### 🔧 Intervention & Mitigation
*   **Strategic Deployment**: Test the impact of barriers, backup generators, and drainage improvements.
*   **Historical Analysis**: Use the **Time Scrubber** to move back and forth through the simulation timeline.
*   **Forcing Profiles**: Adjust environmental variables such as Monsoon Intensity, Tidal Surge, River Overflow, and Soil Saturation.

### 📊 Reporting & Analytics
*   **Comprehensive Reports**: Generate detailed PDF reports of simulation outcomes using `jsPDF`.
*   **Impact Assessment**: Quantify the effectiveness of different intervention strategies on urban service stability.

---

## 🛠️ Technology Stack

*   **Core**: [Next.js 15+](https://nextjs.org/) (App Router), [React 19](https://react.dev/)
*   **State Management**: [Zustand](https://github.com/pmndrs/zustand)
*   **Mapping**: [Leaflet](https://leafletjs.com/) & [React-Leaflet](https://react-leaflet.js.org/)
*   **Styling**: Vanilla CSS (Modern CSS properties and variables)
*   **Data Export**: [jsPDF](https://github.com/parallax/jsPDF)
*   **Language**: [TypeScript](https://www.typescriptlang.org/)

---

## 🚀 Getting Started

### Prerequisites
*   Node.js 18.x or later
*   npm or yarn

### Installation
1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ecolenz.git
   cd ecolenz
   ```
2. Install dependencies:
   ```bash
   npm install
   ```
3. Start the development server:
   ```bash
   npm run dev
   ```
4. Open [http://localhost:3000](http://localhost:3000) in your browser.

---

## 📂 Project Structure

```text
ecolenz/
├── app/                # Next.js App Router (Pages, Layouts, CSS)
├── components/         # Reusable React components (Map, Panels, UI)
├── lib/                # Core simulation logic and utility functions
│   ├── sim-engine.ts   # The "brain" behind hazard propagation
│   ├── seed-data.ts    # Initial infrastructure and scenario data
│   └── types.ts        # TypeScript interfaces and types
├── store/              # Zustand state persistence and actions
├── public/             # Static assets (Map icons, images)
└── tsconfig.json       # TypeScript configuration
```

---

## 🛡️ Resilience Modeling
The simulation engine models **Interdependent Infrastructure Failures (IIF)**. A flood in a specific district might trigger a power substation failure, which in turn causes secondary blackouts in un-flooded regions, demonstrating the cascading nature of urban disasters.

---

## 📄 License
This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

Developed with ❤️ for a more resilient future.
