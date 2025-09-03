# Aispire-Work-Experience-2025

Aispire UK - OOBE Network Configuration Portal
This project was developed as part of a two-week work experience placement with Aispire UK in August 2025.

# Overview
This Out-of-Box Experience (OOBE) program is a network monitoring and failover solution designed for customer appliances. Its primary goal is to provide a simple and effective way to reconfigure network settings when an appliance loses its primary network connection, preventing it from becoming inaccessible on the network.

When a monitored network interface goes down, the program automatically creates a Wi-Fi hotspot. Users can connect to this hotspot and are presented with a captive portal, which serves a web interface for reconfiguring the appliance's network settings, such as setting a new static IP address.

# How It Works
The operational flow is designed to be seamless and automatic:

Monitor: The program actively watches one or more specified network interfaces (e.g., eth0).

Detect Failure: If the link on a monitored interface is lost, the program triggers the scripts to start the Wi-Fi network.

Launch Hotspot: A Wi-Fi hotspot is broadcasted with a unique SSID, allowing a user to connect directly to the appliance.

Captive Portal: Upon connecting, the user's device is automatically redirected to a captive portal.

Reconfigure: The portal provides a simple web interface where the user can:

Set a new static IP address, subnet mask, and gateway.

Make other essential configuration changes.

Apply & Recover: Once the new settings are submitted, the program applies them to the appliance and attempts to reconnect to the network. The hotspot is then disabled, and the program returns to its monitoring state.

# Key Features
Automatic Failover: No manual intervention is required to initiate the recovery process.

Embedded Web Portal: A user-friendly captive portal for easy configuration without needing SSH or direct console access.

Robust Monitoring: Capable of monitoring multiple interfaces for link status.

Headless Operation: Designed specifically for appliances where a screen and keyboard are not available.

# Project Context
This tool was developed during a work experience placement from August 11th to August 22nd, 2025, at Aispire UK. It served as a practical project to solve a real-world challenge in managing network appliances.
