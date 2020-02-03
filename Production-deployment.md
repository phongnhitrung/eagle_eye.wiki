# Overview

This wiki is about recommendations for Intrusion Detection System (IDS) setup and tips for efficient data collection, sensor placement, identification of critical infrastructure along with network and metric visualization.

Based on feedback requesting step-by-step implementation, this wiki can be used as a supplement to the gold paper to implement continuous monitoring in your home. This post will also include specific hardware recommendations and direct links for software download.

# Getting Started
## Our Goal

Gain network visibility into an enterprise, small office, or home network.

## Topology

The topology below may be more relevant toward a small office, but we’ll use segments to emulate a home network. Many home networks may not have a switch or firewall connected (not a bad idea to get one though!)

### Components

| Model     | Component	    | Description | Configure	
| --------- | ------------- | ----------- | ---------- 
| Distributed          | EAGLE_EYE sensor | Capture packets, DPI, forwards alerts, metadata to the master server	| 4 CPU cores, 4G RAM
|           | EAGLE_EYE master	| Analyze alerts, metadat from sensors | 4-8 CPU cores, 8-16GB RAM
|           | Storage Node      | parse and index events, and provide the ability to scale horizontally as overall data intake increases | 4 CPU cores, 4G RAM, and 100GB to 1TB of disk space
| Standalone          | EAGLE_EYE standalone	| 4-8 CPU cores, 8-16GB RAM, and 100GB to 1TB of disk space

### Integrate to your network

![Integrate EAGLE_EYE to your network](https://github.com/phongnhitrung/eagle_eye/blob/master/docs/images/sensor_topology_labeled_full_shadow.png)

## Hardware requirement

| Model     | Hardware	    | Description	
| --------- | ------------- | ------------------------ 
| Distributed          | EAGLE_EYE sensor	| 4 CPU cores, 4G RAM
|           | EAGLE_EYE master	| 4-8 CPU cores, 8-16GB RAM
|           | Storage Node      | 4 CPU cores, 4G RAM, and 100GB to 1TB of disk space
| Standalone          | EAGLE_EYE standalone	| 4-8 CPU cores, 8-16GB RAM, and 100GB to 1TB of disk space
				

## Software installation

Download the EAGLE_EYE ISO. This will be installed on the servers EAGLE_EYE sensor, EAGLE_EYE master, Storage Node or EAGLE_EYE standalone.

