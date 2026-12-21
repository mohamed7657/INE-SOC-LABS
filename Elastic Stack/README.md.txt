# Elastic Stack: The Basics

## Overview
Elastic Stack (formerly known as ELK Stack) is a collection of tools used to collect, store, search, analyze, and visualize data from different sources.

It is widely used in cybersecurity, log management, monitoring, and SOC operations.

## Elastic Stack Components

### 1. Elasticsearch
- A distributed search and analytics engine.
- Stores and indexes collected data.
- Allows fast searching and querying of logs.

### 2. Logstash
- Collects data from multiple sources.
- Processes, filters, and transforms incoming data.
- Sends processed data to Elasticsearch.

### 3. Kibana
- Provides a graphical interface for data visualization.
- Creates dashboards and charts.
- Helps analysts investigate events and monitor systems.

### 4. Beats
- Lightweight data shippers installed on endpoints.
- Collect and forward logs and metrics to Elasticsearch or Logstash.
- Examples: Filebeat, Metricbeat, and Winlogbeat.

## How Elastic Stack Works

1. Beats collect logs and system data.
2. Logstash processes and transforms the data.
3. Elasticsearch stores and indexes the data.
4. Kibana visualizes the data through dashboards.

## Elastic Stack in Cybersecurity

SOC analysts use Elastic Stack to:

- Monitor system and security logs.
- Investigate suspicious activities.
- Detect brute-force attacks.
- Analyze failed login attempts.
- Monitor network and endpoint events.
- Search and investigate security incidents.

## Elastic Stack Architecture

**Data Sources → Beats → Logstash → Elasticsearch → Kibana**


## Screenshots

### 
![Target Application](1.jpg)

### 
![Input Testing](2.jpg)

### 
![Code Injection](3.jpg)

### 
![Result](4.jpg),

### 
![Target Application](5.jpg)

### 
![Input Testing](6.jpg)

### 
![Code Injection](7.jpg)


