# Intercepted Independence Activation SMS

## Challenge
Platform: CSEMA — Cyber Security Practice Lab Powered by Sturtle Security Pvt.Ltd

Scenario :

15 August 2026 — Independence Day.

The CSEMA Cyber Security Practice Lab is conducting a simulated national telecom security exercise as part of its Independence Day Cyber Defence Mission.

During the exercise, CSEMA's monitoring team detects suspicious traffic inside a simulated Jio SMS Gateway environment. A rogue SIM activation message has been intercepted, but its payload has been protected using a multi-stage historical cipher stack.

The security team has recovered two forensic artifacts from the gateway:

sms_gateway_routing.log gsm_7bit_intercept.conf

The intercepted message is associated with the MSISDN:

+*************

The attacker assumed that the legacy cipher combination would be enough to hide the activation message.

Your mission is to investigate the CSEMA-provided evidence, identify the suspicious SMS, recover the encryption parameters, and reverse the cipher stack.

The Independence Day activation window is approaching. Recover the hidden message before the simulated rogue activation can proceed.            

## Solution
We analyse the logs in the lookout for the 'MSISDN' which we find out when we apply a filter.Then we trace the payload checksum and intercept the message.Along the way we also search for any public keys where we also find a vignere key which indicates that it's a vignere cipher.We use a decoder to get the flag but it still does not match the format.It's also ROT13 encoded which upon decoding we get the final flag.               

## Screenshots
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.54.14%E2%80%AFPM.png)                  
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.54.53%E2%80%AFPM.png)              
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.55.01%E2%80%AFPM.png)              
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%202.01.36%E2%80%AFPM.png)                  
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%202.02.00%E2%80%AFPM.png)                  