# 🛠️ CNC PulseTwin v2.0

**AWS Industrial Digital Twin • Edge-to-Cloud Predictive Maintenance**

🔵 **Live Demo (100% Free on GitHub Pages):** https://sirigowriku6-ui.github.io/CNC-PulseTwin-v2.0/

**Same UI as AWS Amplify Version**

> Real-time Digital Twin for CNC Machines — Predicts Bearing Wear, Thermal Overload, Coolant Depletion & Spindle Chatter before breakdown. Live RUL, Health Index & Anomaly Risk graphs.

---

## 👀 What You Will See

- **9 AWS Service Cards on top** (Edge → IoT Core → Kinesis → SageMaker → TwinMaker → Storage → WO+SNS → Cognito → DR)
- **Fault Injection Buttons** - Inject Bearing Wear, Thermal Overload, Coolant Depletion, Spindle Chatter
- **2 Live Graphs** - Timestream Telemetry + SageMaker Life Graphs
- **Auto Work Orders Table + SNS Alerts**
- **Same dark theme front-end as AWS Amplify dashboard**

---

## 🏗️ System Architecture

![CNC PulseTwin Architecture](architecture.png)

**How it works:**
1.  **CNC Machine** (MQTT) sends vibration, temperature, coolant & spindle data
2.  **AWS IoT Core** receives telemetry → **Kinesis** streams it
3.  **SageMaker** predicts RUL & Health Index → **TwinMaker** shows live Digital Twin
4.  **S3 + Timestream** stores data → **Lambda** auto-creates Work Orders
5.  **SNS** sends alerts → **Cognito** secures login

---

## 🚀 Tech Stack

- **Frontend:** HTML, CSS, JavaScript
- **Cloud:** AWS IoT Core, Kinesis, SageMaker, TwinMaker, S3, Timestream, Lambda, SNS, Cognito
- **Deployment:** GitHub Pages

---

## 👩‍💻 Author

**Sirigowri K U**
BE 2nd Year, CSE | AIT Chikkamagaluru
