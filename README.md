# aws-ec2-monitoring-cloudwatch
"Implementation of a real-time infrastructure monitoring and proactive maintenance system using Amazon CloudWatch and EC2."
# AWS Infrastructure Monitoring & Auto-Maintenance

This repository showcases the setup of a robust monitoring system for AWS EC2 instances using **Amazon CloudWatch**. The project demonstrates how to transition from reactive troubleshooting to proactive infrastructure management.

## 🚀 Project Overview
In a production environment, monitoring server health is critical. This project focuses on:
1. **Visibility:** Visualizing EC2 performance through real-time metrics.
2. **Alerting:** Setting up CloudWatch Alarms to notify or take action during resource spikes.
3. **Operational Excellence:** Ensuring high availability by tracking system status checks.

## 🛠 Tech Stack
- **Compute:** Amazon EC2 (Linux)
- **Monitoring Tool:** Amazon CloudWatch
- **Metrics Tracked:** CPU Utilization, Disk Read/Write, Network In/Out, and Status Checks.

## 📌 Key Features & Implementation
- **CloudWatch Dashboards:** Created custom dashboards to monitor multiple instances in a single view.
- **Metric Analysis:** Configured 1-minute and 5-minute sampling periods for granular performance data.
- **Threshold Alarms:** Set up alarms to trigger based on specific performance limits (e.g., CPU > 80%).

## 📊 Proof of Implementation
Below is the real-time request tracking graph generated during the project:

![CloudWatch Monitoring Graph](file:///C:/Users/M%20S%20I/Pictures/project/Screenshot%202026-05-01%20105840.png)

> *This graph illustrates the system's ability to capture and display traffic/request spikes accurately.*

## 🎯 Learning Outcomes
- Understanding the difference between Basic and Detailed Monitoring.
- Configuring CloudWatch Alarms for automated maintenance.
- Leveraging data to improve infrastructure cost-efficiency and performance.

---
**Developed by Issara**
