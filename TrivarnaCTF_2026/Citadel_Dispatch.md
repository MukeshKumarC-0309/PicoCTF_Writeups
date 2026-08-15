# Citadel Dispatch

## Challenge
The Independence Day citadel desk uses an offline dispatch VM to verify rehearsal manifests before the dawn ceremony.

The VM has a small heap, reusable dispatch records, and a strict-looking program checksum. The sample program only reaches the public status action. A crafted program can reuse an old handle at exactly the wrong moment and rewrite the final dispatch record.           

## Solution

The attack takes advantage of the fact that both the user allocation and the dispatch record are **48 bytes**.

First, the program allocates 48 bytes to handle `0`. Then it frees handle `0`.

Next, the VM creates the dispatch record. Since the freed 48-byte block is available, the VM reuses that same memory for the dispatch record.

Handle `0` still points to this memory, so we can use it to modify the dispatch record even though the original allocation was already freed.

We overwrite three fields:

- `action` with `3`
- `route` with `AUG15`
- `token` with the required 8-byte SHA-256 value

The dispatch function checks these values before performing the final operation.The script creates a malicious `.cdp` program containing the required instructions.It first calculates the checksum required for each `WRITE` operation:

```python
def write_checksum(data, handle, offset):
    return (sum(data) + handle + offset) & 0xff
```
This follows the same calculation used by the VM when validating writes.
The script then calculates the required token:
```python
token = hashlib.sha256(
    b"CITADEL|" + DATE
).digest()[:8]
```
It builds the program with this sequence:
```text
Allocate 48 bytes to handle 0
Free handle 0
Create the dispatch record
Write action 3 using handle 0
Write AUG15 using handle 0
Write the valid token using handle 0
Call the dispatch
```
The old handle is the important part. Even though handle `0` was freed, the VM still allows it to perform these writes.

Finally, the script calculates the program's 3-byte checksum:

```python
checksum = hashlib.sha256(
    body + bytes([count])
).digest()[:3]
```

The dispatch record is created in memory that previously belonged to handle `0`.

Because the VM does not invalidate the old handle, `WRITE` through handle `0` changes the dispatch record.

The modified record contains the values required by the dispatch checks, so the VM proceeds to the protected path.

The program checksum does not prevent the UAF. It only verifies that the crafted program itself has not been incorrectly formatted.

**Attack:** Use-After-Free through a stale heap handle.  
**Target:** The dispatch record.  
**Impact:** Modify the dispatch record and reach the protected dispatch path.

## Screenshots
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%203.33.01%E2%80%AFPM.png)                      
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%203.31.43%E2%80%AFPM.png)                      
![alt text](file:///Users/bm_redlegend_5107/Desktop/Screenshot%202026-08-15%20at%203.33.12%E2%80%AFPM.png)