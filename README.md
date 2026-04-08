# Motorsports end to end data pipeline
##  Table of Contents

- [About the Project](#about-the-project)
- [Project Features](#project-features)
- [Architecture](#architecture)
- [Tech Stack](#tech-stack)
- [Setup & Installation](#setup--installation)
- [Challenges & Learnings](#challenges--learnings)
  
## About the Project

This project implements a **real-time data engineering pipeline** that simulates a Formula 1 racing environment by continuously streaming telemetry, weather, and pit stop data.

The system ingests **high-frequency streaming data**, processes it using a **distributed stream processing engine**, enriches it with **machine learning models**, and stores the results for **real-time querying and visualization**.

Designed to reflect **production-grade streaming architectures**, the pipeline demonstrates how multiple data sources can be:

- ingested in real time
- processed with low latency
- enhanced with analytics and ML
- monitored and visualized continuously


## Project Features

- **Real-time streaming pipeline** using Kafka, Flink, and PostgreSQL  
- **Multi-stream data integration** (Telemetry, Weather, and Pitstop streams)  
- **Machine learning integration** within stream processing  
- **Anomaly detection** using Isolation forest  
- **Tire health prediction** using XGBoost  
- **Live data visualization** through Streamlit and Grafana dashboards  
- **System monitoring and observability** using Prometheus  
- **Fully containerized deployment** using Docker  

## Architecture

This project follows a **real-time streaming architecture**, where data flows through multiple distributed components for ingestion, processing, storage, and visualization.

### Data flow explanation

#### 1. Python producers (Data generators)

- Generate **simulated real-time data**:
  - Telemetry (speed, RPM, GPS)
  - Weather (temperature, rain)
  - Pitstop events  
- Act as **data sources** for the pipeline  
- Push events continuously into **Kafka topics**


#### 2. Apache Kafka (Streaming layer)

- Used as a **distributed messaging system**  
- Handles **high-throughput, real-time ingestion**  
- Stores data in 3 separate topics:
  - `telemetry_stream`
  - `weather_stream`
  - `pitstop_stream`

**Why Kafka?**

- Decouples producers and consumers  
- Fault-tolerant and scalable  
- Enables real-time streaming pipelines  


#### 3. Apache Flink (Stream processing engine)

- Consumes data from **Kafka topics**  
- Performs **real-time transformations and analytics**

**What it does:**

- Multi-stream join (Telemetry + Weather)  
- Rolling average speed calculation  
- Machine learning inference:
  - Anomaly detection (using isolation Forest)
  - Tire health prediction (using XGBoost)
- Filters invalid data (DLQ handling)  
- Sends alerts to Kafka  

**Why Flink?**

- True real-time (low-latency) processing  
- Stateful stream processing  
- Built-in fault tolerance and checkpointing  


#### 4. PostgreSQL (Storage layer)

- Stores **processed and enriched data**

**Used for:**

- Analytical queries  
- Dashboard data source  
- Persistent storage  

**Why PostgreSQL?**

- Reliable relational database  
- Easy integration with dashboards  
- Suitable for structured analytical data  


#### 5. Streamlit Dashboard (Application layer)

- Provides **real-time visualization of race data**

**Displays:**

- Speed trends  
- Rolling averages  
- Anomaly alerts  
- Tire health predictions  
- Track heatmap  

**Why Streamlit?**

- Fast to build interactive dashboards  
- Ideal for prototyping real-time apps  


#### 6. Prometheus (Monitoring layer)

- Collects **system and application metrics** from Flink  

**Tracks:**

- Throughput  
- Task performance  
- Resource usage  

**Why Prometheus?**

- Industry standard monitoring tool  
- Pull-based metrics collection  
- Works seamlessly with Grafana  


#### 7. Grafana (Visualization layer)

- Visualizes **metrics collected by Prometheus**

**Used for:**

- Monitoring system health  
- Observing pipeline performance  
- Debugging bottlenecks  

**Why Grafana?**

- Powerful dashboards  
- Real-time monitoring  
- Industry-standard observability tool  


#### 8. Docker (Infrastructure layer)

- Containerizes **all components**

**Why Docker?**

- Ensures consistent environment  
- Easy setup and deployment  
- Isolates services (Kafka, Flink, DB, etc.)  

### How Everything Connects

- Producers send data to **Kafka topics**  
- Flink consumes from Kafka and processes it, then writes to **PostgreSQL**  
- Streamlit reads from PostgreSQL and displays analytics  
- Flink exposes metrics and **Prometheus scrapes them**  
- Grafana connects to Prometheus for visualizes metrics  

### Key Design Principles

- **Decoupled architecture** (Kafka separates producers & consumers)  
- **Real-time processing** (Flink handles streaming data instantly)  
- **Fault tolerance** (checkpointing + DLQ handling)  
- **Scalability** (distributed components)  
- **Observability** (Prometheus + Grafana)  

## Tech Stack

| Layer              | Tool                    | Purpose |
|-------------------|--------------------------------------|--------|
| Data Ingestion     | Apache Kafka (KRaft mode)            | Real-time data streaming and message brokering |
| Stream Processing  | Apache Flink                         | Real-time data processing and analytics |
| Data Storage       | PostgreSQL                           | Persistent storage for processed data |
| Machine Learning   | Scikit-learn, XGBoost                | Anomaly detection and tire health prediction |
| Data Producers     | Python                               | Simulating telemetry, weather, and pitstop streams |
| Visualization      | Streamlit                            | Real-time analytics dashboard |
| Monitoring         | Prometheus                           | Metrics collection and system monitoring |
| Observability      | Grafana                              | Visualization of system metrics and performance |
| Containerization   | Docker, Docker Compose               | Environment setup and service orchestration |

## Setup & Installation

Follow the steps below to run the complete real-time motorsports data pipeline locally.

### Prerequisites

Ensure the following are installed on your system:

- Docker & Docker Compose  
- Python 3.8+  
- Git  

Verify installations:

```bash
docker --version
docker compose version
python --version
```
1. Clone the repo
```
git clone https://github.com/pavit15/data-eng-proj.git
cd data-eng-proj
```
2. Start Docker container
```
docker compose down -v
docker compose up -d
```
This will start all required services:

Kafka (KRaft mode)

Apache Flink (JobManager & TaskManager)

PostgreSQL

Prometheus

Grafana

Streamlit Dashboard

Verify running containers:
```
docker ps
```

3. Create kafka topics
Enter the container
```
docker exec -it kafka bash
```
Creation of topics:
```
kafka-topics --create --topic telemetry_stream --bootstrap-server localhost:9092 --partitions 3 --replication-factor 1

kafka-topics --create --topic weather_stream --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1

kafka-topics --create --topic pitstop_stream --bootstrap-server localhost:9092 --partitions 1 --replication-factor 1
```
Verify:
```kafka-topics --list --bootstrap-server localhost:9092```

4. Setup Python environment for producers
```
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
```

5. Run data producers
In a new terminal window, run each of them:
```
python telemetry_producer.py
python weather_producer.py
python pitstop_producer.py
```

These scripts will continuously stream data into Kafka.

6. Setup PostgreSQL table

Enter PostgreSQL container:
```
docker exec -it postgres psql -U admin -d telemetry
```
Run schema:
```
\i schema.sql
```
Exit:
```
\q

```
7. Run Flink job

Submit the Flink job
```
docker exec -it jobmanager flink run -py /opt/flink/usrlib/flink_job.py
```
Access Flink UI at:
```
http://localhost:8081
```

8.  Verify Data in PostgreSQL
```
docker exec -it postgres psql -U admin -d telemetry
SELECT * FROM telemetry_processed LIMIT 10;
```
9. Streamlit dashboard

Open:
```
http://localhost:8501
```
Displays:

Real-time telemetry data
Speed trends
Anomaly detection
Tire health predictions

10. Access Prometheus

Open:
```
http://localhost:9090
```
Check:

Status > Targets
Ensure Flink services are UP

11. Access Grafana

Open:
```
http://localhost:3000
```
Login using
```
Username: admin  
Password: admin
```

12. Add Prometheus as data Source in Grafana

Go to Settings -> Data Sources -> Add Data Source

Select Prometheus

Set URL:
```
http://prometheus:9090
```
Click Save & Test

13. Create Dashboards in Grafana

Use the following sample queries:
```
flink_taskmanager_Status_JVM_CPU_Load
flink_taskmanager_job_task_operator_numRecordsIn
flink_taskmanager_job_task_operator_numRecordsOut
```

Note:

Ensure all containers are running before starting producers

If issues occur, restart services:
```
docker compose down -v
docker compose up -d
```
Kafka uses KRaft mode (no ZooKeeper)

## Challenges & Learnings

#### 1. Kafka setup in KRaft mode
- Setting up Kafka without ZooKeeper required understanding **KRaft architecture**
- Faced issues with **cluster ID configuration and broker setup**
- Debugging container networking and listener configurations was challenging  

Gained a solid understanding of modern Kafka architecture and how distributed brokers communicate in KRaft mode.

#### 2. Flink integration in docker
- Encountered missing dependencies and import issues in the Flink environment  
- Required rebuilding Docker images multiple times  
- Debugging errors was difficult due to distributed execution  
 
Learned how to properly configure Flink jobs in containerized environments and handle dependency management.

#### 3. Multi-stream processing & joins
- Combining telemetry and weather streams required careful handling of state  
- Ensuring correct data flow and synchronization was complex  
 
Understood how stateful stream processing works and how to manage multiple data streams effectively.

#### 4. Machine Learning integration in streaming
- Integrating ML models inside Flink required handling:
  - Model loading
  - Feature consistency
  - Runtime performance  

Learned how to embed ML inference into real-time pipelines without breaking latency constraints.

#### 5. Prometheus and flink integration
- Faced compatibility issues between Flink and Prometheus metrics  
- Required correct configuration of metrics reporter and ports  

Gained hands-on experience in setting up monitoring systems and exposing application metrics.

#### 6. Docker networking issues
- Services could not communicate due to incorrect hostnames and ports  
- Required understanding of **Docker internal networking vs localhost**

Learned how containerized services communicate using service names and internal networks.

#### 7. Data quality and error handling
- Streaming data sometimes contained invalid or incomplete records  
- Needed a mechanism to handle failures without breaking the pipeline  

Implemented **Dead Letter Queue (DLQ)** and safe parsing to ensure pipeline robustness.


### Key Learnings

- Built a strong understanding of **real-time data pipelines**  
- Learned how to design **fault-tolerant streaming systems**  
- Gained experience in **distributed system debugging**  
- Understood the importance of **observability and monitoring**  
- Learned how to integrate **machine learning into data engineering workflows**  
- Developed skills in **end-to-end pipeline design and deployment**  


### Takeaway

This project provided hands-on experience in building a **production-like streaming system**, covering everything from data ingestion to monitoring, and highlighted the challenges involved in real-world data engineering systems.
