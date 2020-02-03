# Overview

This wiki is about recommendations for Intrusion Detection System (IDS) setup and tips for efficient data collection, sensor placement, identification of critical infrastructure along with network and metric visualization.

Based on feedback requesting step-by-step implementation, this wiki can be used as a supplement to the gold paper to implement continuous monitoring in your home. This post will also include specific hardware recommendations and direct links for software download.

# Getting Started
## Our Goal

Gain network visibility into an enterprise, small office, or home network.

## Topology

The topology below may be more relevant toward a small office, but we’ll use segments to emulate a home network. Many home networks may not have a switch or firewall connected (not a bad idea to get one though!)

### Distributed model

![Distributed model](https://github.com/phongnhitrung/eagle_eye/blob/master/docs/images/distributed.png)

### Standalone model

![Standalone model](https://github.com/phongnhitrung/eagle_eye/blob/master/docs/images/standalone.png)

### Integrate to your network

![Integrate EAGLE_EYE to your network](https://github.com/phongnhitrung/eagle_eye/blob/master/docs/images/sensor_topology_labeled_full_shadow.png)

## Hardware requirement

| Model     | Hardware	    | Description	
| --------- | ------------- | ------------------------ 
| Distributed          | EAGLE_EYE sensor	| 
|           | EAGLE_EYE master	| 
|           | Storage Node      | 
| Standalone          | EAGLE_EYE standalone	| 
				

## Software requirement

Download the EAGLE_EYE ISO. This will be installed on the servers EAGLE_EYE sensor, EAGLE_EYE master, Storage Node or EAGLE_EYE standalone.

