# Azure Monitoring + Incident Simulation Lab

## Overview

This project demonstrates how to implement monitoring, alerting, log collection, dashboard visualisation, and basic incident response in Microsoft Azure using native Azure monitoring services.

In this lab, an Azure Virtual Machine was deployed and monitored using Azure Monitor and Log Analytics. A high CPU usage scenario was intentionally generated on the VM to simulate a performance incident. Monitoring configurations were then used to detect the issue, trigger an alert, and notify the administrator through an Action Group email notification.

The lab also includes diagnostic settings to ensure relevant platform logs and metrics are collected for analysis. Using Log Analytics, queries were run to investigate system activity and monitor the health of the environment. A dashboard was created to provide a visual view of important metrics such as CPU usage and system performance trends.

As part of the incident simulation exercise, a controlled outage was introduced and documented using a simple incident response process. This demonstrates how cloud engineers handle monitoring, troubleshooting, and service restoration in real-world environments.

## Objectives

- Deploy and monitor an Azure Virtual Machine
- Connect VM monitoring to Log Analytics
- Export Azure Activity Logs for investigation
- Create an Action Group for notifications
- Configure a high CPU alert rule
- Simulate CPU stress on the VM
- Validate alert firing and email notification
- Run KQL queries in Log Analytics
- Build a monitoring dashboard
- Simulate and investigate a VM outage

## Architecture Components

- Resource Group: `rg-monitoring-lab`
- Azure Virtual Machine: `vm-ops`
- Log Analytics Workspace: `law-monitoring-lab`
- Azure Monitor
- Azure Activity Log
- Action Group: `ag-monitoring-email`
- Metric Alert Rule: `alert-vm-highcpu`
- Monitoring Dashboard: `dash-monitoring-lab`

## Architecture Diagram
<img width="619" height="402" alt="image" src="https://github.com/user-attachments/assets/ac9ba9f4-99c5-439f-9814-c0c288bc8bbd" />


## Azure Services and Tools Used

### Azure Services

- Azure Virtual Machines
- Azure Monitor
- Log Analytics Workspace
- Azure Activity Log
- Azure Alerts
- Action Groups
- Azure Dashboard

### Tools

- Microsoft Azure Portal
- Kusto Query Language (KQL)
- SSH
- Linux stress tool

## Implementation Summary

1. Created the resource group `rg-monitoring-lab`
2. Created the Log Analytics Workspace `law-monitoring-lab`
3. Deployed the Ubuntu VM `vm-ops`
4. Verified SSH connectivity to the VM
5. Enabled VM monitoring and connected it to Log Analytics
6. Configured diagnostic settings to send Azure Activity Logs to the workspace
7. Created an Action Group for email notifications
8. Configured a high CPU alert rule using Percentage CPU
9. Simulated high CPU usage with the `stress` tool
10. Confirmed alert trigger and email notification
11. Ran KQL queries in Log Analytics
12. Created a dashboard for CPU, network, and disk metrics
13. Simulated a VM stop/start incident and investigated the event logs

## Validation Performed

- Confirmed VM connectivity over SSH
- Verified telemetry collection in Log Analytics
- Confirmed Azure Activity Log export to the workspace
- Verified that the CPU alert rule fired successfully
- Confirmed email notification from the Action Group
- Queried activity, heartbeat, and performance data in Log Analytics
- Verified dashboard tiles for CPU, network, and disk metrics
- Confirmed stop and start operations were captured in Activity Log and Log Analytics

## Key Learning Outcomes

- How to monitor Azure resources using Azure Monitor and Log Analytics
- How to configure alerts and Action Groups for operational visibility
- How to use KQL for investigation and validation
- How to visualise performance metrics with Azure dashboards
- How to simulate and investigate a simple operational incident in Azure

## Project Value

This lab reflects day-to-day cloud operations work where monitoring, alerting, investigation, and response are essential for maintaining service reliability.
