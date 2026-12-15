# 🅿️ CNC PulseTwin v2.0
### AWS Industrial Digital Twin • Edge-to-Cloud Predictive Maintenance

**🌐 Live Demo (100% Free on GitHub Pages):**
👉 https://sirigowriku6-ui.github.io/CNC-PulseTwin-v2.0/

**📱 Same UI as AWS Amplify Version**

> Real-time Digital Twin for CNC Machines — Predicts Bearing Wear, Thermal Overload, Coolant Depletion & Spindle Chatter **before** breakdown. Live RUL, Health Index & Anomaly Risk graphs.

![Dashboard](https://img.shields.io/badge/Status-LIVE-green) ![AWS](https://img.shields.io/badge/AWS-IoT%20%7C%20SageMaker%20%7C%20TwinMaker-orange) ![Free](https://img.shields.io/badge/Cost-100%25%20Free-blue)

---

## 📸 What You Will See

- 9 AWS Service Cards on top (Edge → IoT Core → Kinesis → SageMaker → TwinMaker → Storage → WO+SNS → Cognito → DR)
- Fault Injection Buttons - Inject Bearing Wear, Thermal Overload, Coolant Depletion, Spindle Chatter
- 2 Live Graphs - Timestream Telemetry + SageMaker Life Graphs
- Auto Work Orders Table + SNS Alerts
- Same dark theme front-end as AWS Amplify dashboard

---

## 🏗️ System Architecture

### Architecture Diagram - Same as Diagram (2 Rows x 5 Boxes)

```mermaid
flowchart LR
    subgraph TOP["TOP ROW - DATA PIPELINE"]
    A["1. EDGE<br/>MQTT / OPC-UA<br/>CNC Sensors<br/>Vibration • Temp • Load"] --> B["2. AWS IoT CORE<br/>MQTT Broker<br/>cnc/pulsetwin/v2/telemetry<br/>Local-Fallback Mode"]
    B --> C["3. KINESIS<br/>Data Streams<br/>2 Active Shards<br/>Real-time Ingestion"]
    C --> D["4. SAGEMAKER<br/>Random Forest + ISO<br/>Anomaly Detection<br/>RUL Prediction"]
    D --> E["5. IoT TWINMAKER<br/>3 Active Twins<br/>CNCPulseTwinWorkspace<br/>3D Digital Twin"]
    end
    E --> F["6. TIERED STORAGE<br/>Timestream Hot<br/>DynamoDB + RDS + S3<br/>53 Batches"]
    F --> G["7. WORK ORDERS + SNS<br/>Auto Work Orders<br/>SNS Alerts<br/>Closed-Loop"]
    G --> H["8. COGNITO RBAC<br/>PlantAdmin Role<br/>5/5 Scopes Active<br/>Secure Login"]
    H --> I["9. MULTI-REGION DR<br/>Primary: us-east-1<br/>Standby: us-west-2<br/>Auto Failover"]
    I --> J["10. DIGITAL TWIN UI<br/>Live Dashboard<br/>Life Graphs • Fault Injection<br/>GitHub Pages / Amplify"]
