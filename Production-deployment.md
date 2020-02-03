Overview
This wiki is about recommendations for Intrusion Detection System (IDS) setup and tips for efficient data collection, sensor placement, identification of critical infrastructure along with network and metric visualization.

Based on feedback requesting step-by-step implementation, this wiki can be considered as a supplement to the gold paper to implement continuous monitoring in your home. This post will also include specific hardware recommendations and direct links for software download.

Getting Started
Hardware
First we’ll need to get a few pieces of hardware.

Hardware	Description	
TAP or Switch	TAP or Switch that supports spanning Dualcomm-DCGS-1000Base-T	
Server	Server will run SELKS – See below for minimum requirements	
Dual NIC Card	Server should be equipped with two ports. One for management and another for sniffing. NICs available here	$46
Management Switch	Network switch to separate your management network.	$10-$400+
ISP Provided Router	This is the DSL/Cable modem provided by your internet provider	Monthly Bill
A few caveats:
All products with links are personal preference. I’m sharing the setup of my network, but feel free to use replacements.
There are many ways to monitor network traffic. Network TAPs are the cleanest way to do it. The recommended TAP above serves as a gigabit switch and can be powered by a USB. Choose a TAP that suits you. In many cases, 100Mbps is okay, but may suffer from packet loss if the network operates at greater speeds.
It is possible to listen on the same interface that your management port is on (the port with an IP address), but it is best to have a dedicated interface.
Per SELKS Github the minimal configuration for production usage is 2 cores and 4 Gb of memory. As Suricata and Elastisearch are multithreaded, the more cores you have the better it is. Memory is used by ElasticSearch for indexing network traffic. High traffic networks will require more memory. I have 32GB on my sensor, of which 12-19GB is consistently in use. See Running SELKS in production page for more info.
Software
Next, we’ll need to download SELKS.

Download the SELKS ISO. This will be installed on the server.
Our Goal
Gain network visibility into an enterprise, small office, or home network.

Here is an example of a network topology. The topology below may be more relevant toward a small office, but we’ll use segments to emulate a home network. Many home networks may not have a switch or firewall connected (not a bad idea to get one though!)

