# Ghosts in the smart office

## Challenge 
Platform: CSEMA — Cyber Security Practice Lab

Scenario

15 August 2026 — Independence Day.

As part of the CSEMA Independence Day Cyber Defence Exercise, a simulated smart-office facility is being monitored by the Security Operations Center (SOC).

The facility's IoT platform controls several critical devices, including:

Security cameras Electronic door locks Intrusion alarms Environmental sensors

During the Independence Day security exercise, the office suddenly begins behaving strangely.

Security cameras reboot unexpectedly. Several electronic doors unlock without authorization. The building's security alarms are disarmed without any scheduled maintenance activity.

The SOC initially suspects a malfunction in the IoT management platform. However, network monitoring reveals unusual MQTT traffic occurring at the exact time the devices begin behaving abnormally.

The SOC has preserved two critical forensic artifacts:

mqtt_capture.pcap broker.log

Your mission is to reconstruct what happened by analyzing the captured MQTT traffic and Mosquitto broker logs.

## Solution
So first we observe the broker.log where in the beginning we observe the normal commands sent by the IOT devices.But after a point we see a new entry with rogue_gateway makes a connection and starts sending a request to the server.We try to replicate the action by analysing the PCAP file by matching the timelines where we observe that the rogue_gateway connection makes a command and then says a payload of the format SEQ:1|XKEY:0x5a|ENC:0037223200692e2e39020b69022d6767 multiple times with different sequences.Hence we take all of that down and perform XOR operations to get individual part of the flag which when concatenated gives us the flag.            

## Screenshots
![alt text](image-5.png)                
![alt text](image-6.png)                    

