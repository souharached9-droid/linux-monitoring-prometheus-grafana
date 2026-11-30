# 🖥️ Network or Service Monitoring with Prometheus

## 📌 Project Overview

This mini-project was carried out as part of the **Network Administration** course. It focuses on implementing a monitoring solution for a Linux machine using three open-source tools: **Prometheus, Node Exporter, and Grafana**.

The main goal is to collect, analyze, and visualize system metrics in real time, including CPU usage, RAM, disk space, and network traffic.

## 🎯 Project Objectives

- Understand the principles of system and network monitoring.
- Install and configure Prometheus, Node Exporter, and Grafana.
- Collect system metrics from a Linux machine.
- Query monitoring data using PromQL.
- Create interactive dashboards with Grafana.
- Observe system behavior under artificial workload.

## 🛠️ Technologies Used

| Technology | Role |
|---|---|
| Ubuntu | Monitored operating system |
| VirtualBox | Virtualization environment |
| Node Exporter 1.7.0 | Collects system-level metrics |
| Prometheus 2.45.0 | Collects, stores, and queries metrics |
| Grafana 13.3.2 | Visualizes metrics and creates dashboards |
| PromQL | Prometheus Query Language |
| stress-ng | Generates artificial system load for testing |

## 🏗️ Project Architecture

The monitoring solution consists of three main components:

1. **Node Exporter:** Collects information about the Linux machine and exposes metrics on port `9100`.
2. **Prometheus:** Scrapes metrics every 15 seconds, stores them, and allows queries using PromQL. It uses port `9090`.
3. **Grafana:** Connects to Prometheus to display monitoring data through graphs and gauges.

**Monitoring workflow:**

`Ubuntu Machine → Node Exporter → Prometheus → Grafana`

## 📊 Monitored Metrics

The project focuses on monitoring the following resources:

- **CPU:** Processor utilization.
- **RAM:** Used and available memory.
- **Disk:** Disk space utilization.
- **Network:** Incoming and outgoing network traffic.

## 🧪 Tests Performed

Seven PromQL queries were performed to analyze the monitored system:

1. Checking service status.
2. Monitoring CPU utilization.
3. Monitoring RAM usage.
4. Checking available memory.
5. Monitoring disk space usage.
6. Measuring incoming network traffic.
7. Measuring outgoing network traffic.

An additional test using `stress-ng` was performed to generate artificial CPU and memory load and observe the resulting changes in Grafana.

## ✅ Results

| Indicator | Result |
|---|---:|
| Active targets | 2 / 2 UP |
| PromQL queries | 7 |
| Grafana gauges | 4 |
| Scrape interval | 15 seconds |

The results confirm that metric collection and visualization are working correctly.

## 📂 Repository Contents

- `Supervision-avec-Prometheus-GT2-vfinale.html`: Interactive HTML presentation containing project explanations, implementation steps, and screenshots.

## 🚀 View the Presentation

The project presentation is available in interactive HTML format.

Once GitHub Pages is enabled, it can be accessed directly through a web browser:

[View the interactive project presentation](https://souharached9-droid.github.io/linux-monitoring-prometheus-grafana/Supervision-avec-Prometheus-GT2-vfinale.html)

## 🔮 Future Improvements

A possible improvement would be to implement an alerting system to detect critical situations and notify the system administrator whenever a monitored threshold is exceeded.

## 👩‍💻 Project Team

- Amal Chemakh
- Souha Rached
- Azza Kahloun
- Imen Ben Aïcha
- Chaima Madani

**Class:** GT2  
**Course:** Network Administration  
**Academic Year:** 2026–2027

---

*University mini-project: Linux system monitoring using Prometheus, Node Exporter, and Grafana.*
