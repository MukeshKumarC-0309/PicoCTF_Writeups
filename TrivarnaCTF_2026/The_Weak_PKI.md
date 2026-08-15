# Operation Tricolor: The Weak PKI

## Challenge
analysts are auditing a simulated internal Public Key Infrastructure (PKI) used to secure communications across critical digital services.

During the investigation, the CSEM security team discovers that the internal PKI has been issuing RSA certificates with an insecurely small public exponent.

Several certificates and corresponding forensic records have been collected from the affected environment. The configuration weakness may allow an attacker to exploit the RSA implementation and recover information that should have remained protected.

The incident response team has provided the relevant PKI artifacts for analysis.

Your mission is to investigate the certificates, identify the RSA weakness, and use mathematical analysis to recover the protected secret.

## Solution

First I go through the log file where a majority of the logs are of normal action until i reach 2 logs with ciphertext and the values of n and e.I copy them and use an online decoder to uncover the flag.             

## Screenshot
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.29.28%E2%80%AFPM.png)              

![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.29.55%E2%80%AFPM.png)                  