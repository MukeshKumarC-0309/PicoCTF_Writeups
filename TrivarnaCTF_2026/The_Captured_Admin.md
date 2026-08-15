# Operation Tricolor: The Captured Admin Token

## Challenge
Cyber Defence Exercise, the CSEMA Security Operations Team is investigating suspicious activity inside a simulated government network.

During the investigation, analysts discover that an internal authentication service has been using a repeating **** to protect session tokens.

Unfortunately, an administrative session token was captured in the organization's proxy logs.

The captured token appears encrypted, but the authentication service's implementation contains a weakness: the encryption relies on a repeating ****, making the ciphertext vulnerable to cryptanalysis when enough information is available.

The attacker believed that the encrypted token could not be recovered from the proxy logs.

CSEMA needs you to prove otherwise.

Your mission is to investigate the proxy evidence, analyze the encrypted session token, determine the repeating-key **** pattern, and recover the hidden administrative credential.

## Solution
Here we first access the audit log file which has a lot of normal activity going on.But 2 events take precedence,one with a hex token and another with a key.So we apply the XOR operation between the two to get the final answer.

## Screenshots
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.37.34%E2%80%AFPM.png)                  
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.37.46%E2%80%AFPM.png)                  
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.44.15%E2%80%AFPM.png)                  