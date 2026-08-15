# U-The Endless Archive

## Challenge
A seemingly harmless archive has been recovered during an investigation. Initial analysis reveals that it contains another encrypted archive, which contains another, and another, and another… Each layer hides the password required to unlock the next one. The passwords are encoded and must be recovered before proceeding further. Can you navigate through all the layers and recover the final secret?

## Solution
We were presented with a zip file with no clue whatsoever.First i tired the brute force method using popular wordlists but to no avail.Then i tried "independence day" themed passwords and lucked out on "Freedom1947" which unlocked the first zip which had another zip and its passcode but base64 encoded.Then i opened the second zip archive which revealed the same pattern over and over again.Hence i devised a python script to automate the process which finally opened the last file which had flag.txt which upon opening revealed a ROT19 encoded flag(similar to cipher-chain).Decoding it gave us the right flag.

## Screenshots
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.08.39%E2%80%AFPM.png)                      
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%201.09.15%E2%80%AFPM.png)              







