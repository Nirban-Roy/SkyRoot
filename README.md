<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:0284c7,50:0d9488,100:15803d&height=180&section=header&text=SkyRoot&fontColor=ffffff&fontSize=46&fontAlignY=35&desc=Drone-Borne%20Soil%20Monitoring&descAlignY=58" alt="SkyRoot" />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black) ![MQTT](https://img.shields.io/badge/MQTT-660066?style=for-the-badge&logo=mqtt&logoColor=white) ![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)

**[🚀 Live demo](https://nirban-roy.github.io/SkyRoot/)**

</div>

A live soil dashboard that shows temperature, humidity, pH and NPK from two ESP32 sensor nodes over MQTT. It is the viewing side of a drone-borne soil monitoring concept, where a drone with a Raspberry Pi visits cylindrical probe nodes planted in the soil.

## ✨ Features

| | |
|---|---|
| 📡 **Live over MQTT** | Updates every second from two nodes |
| 🌡️ **Six readings** | Temperature, humidity, pH, N, P and K |
| 🟢 **Node status** | Each card says if its node is live or offline |
| 🔀 **Two brokers** | Listens on two public brokers, so one outage does not matter |
| 📱 **Phone and laptop** | A clean light page that fits any screen |

## 🔄 How it works

```mermaid
flowchart TD
    P1(["Soil probes 1"]) --> N1["ESP32 Node 1"]
    P2(["Soil probes 2"]) --> N2["ESP32 Node 2"]
    N1 -->|"readings"| B[("MQTT broker on the drone")]
    N2 -->|"readings"| B
    B -->|"live data"| W[/"SkyRoot website"/]
    B -->|"live data"| A[/"SkyRoot Android app"/]
    W -. "commands" .-> B
    B -. "commands" .-> N1
    B -. "commands" .-> N2
    classDef input fill:#1D4ED8,stroke:#0B2A6F,color:#FFFFFF,stroke-width:2px
    classDef process fill:#6D28D9,stroke:#3B0F7A,color:#FFFFFF,stroke-width:2px
    classDef data fill:#047857,stroke:#023D2C,color:#FFFFFF,stroke-width:2px
    classDef output fill:#B45309,stroke:#5C2A04,color:#FFFFFF,stroke-width:2px
    class P1,P2 input
    class N1,N2 process
    class B data
    class W,A output
```

In this demo the broker is a free public one (Mosquitto, with HiveMQ as backup) instead of a broker running on the drone. The website, and the Android app made for it, only read what the nodes publish.

What is real and what is sample data:

- Temperature and humidity are real only on a node that has the sensor fitted. Otherwise the node sends calibrated sample values.
- pH and N, P, K are calibrated sample values for now, because those probes are not connected yet.
- This page only displays what the nodes publish. The topics sit on free public brokers, so treat the data as a demo.

## ▶️ Run it

```bash
git clone https://github.com/Nirban-Roy/SkyRoot.git
```

Then open `index.html` in a web browser. You can also use the live demo link above.

1. The page needs internet, because it loads the MQTT library.
2. Turn on the phone hotspot that the nodes use and power both ESP32 nodes. They connect on their own in about 20 seconds.
3. Until a node sends data, its card shows "waiting" and the page shows "Waiting for the nodes". Nothing is shown without the nodes, because there is no built-in sample mode.

## 🗂️ Directory structure

```text
SkyRoot/
└── index.html
```

<div align="center">

Made by **[Nirban Roy](http://www.nirbanroy.com)**

</div>
