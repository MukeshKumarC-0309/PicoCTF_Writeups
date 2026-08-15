# Operation Tricolor: The Forged Admin Token

## Challenge
Platform: CSEMA — Cyber Security Practice Lab

security analysts are investigating a simulated administrative portal used to coordinate critical digital infrastructure during the national celebrations.

During a routine security audit, the CSEMA team discovers a serious weakness in the portal's authentication mechanism.

The portal uses JSON Web Tokens (JWTs) for administrator authentication. However, the application incorrectly accepts tokens using the JWT algorithm:

alg:*****

An administrator token has also been captured in the authentication audit logs:

jwt_access_audit.log

The security team suspects that an attacker could manipulate the captured JWT and bypass the portal's signature verification.

Your mission is to analyze the captured token, understand the authentication flaw, and demonstrate the impact by crafting a valid administrative JWT for the simulated CSEM portal.             

## Solution
So here we start off by analysing the log file where amongst all the normal activity there are 2 abnormal logs.One had the intercept JWT Admin Token in the format of HEADER.PAYLOAD.SIGNATURE.What made these log unique was that there was no signature.Hence i first took the header which was base 64 encoded and i got 
{
  "alg": "none",
  "typ": "JWT"
} which implies no algorithm is used.Hence i use the same base64 decoder to uncover the payload which had
{
  "sub": "sysadmin",
  "role": "admin",
  "flag": "flag{.........}"
} thereby succesfully completing the challenge.

## Screenshots
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.46.29%E2%80%AFPM.png)                  
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.51.03%E2%80%AFPM.png)              
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.51.16%E2%80%AFPM.png)          