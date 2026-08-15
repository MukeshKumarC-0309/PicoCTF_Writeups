# CSEMA PNG File-Carving & Steganography Write-Up

**Final flag:** `CSEMA{4lph4_ch4nn3l_n0b0dy_ch3cks}`

## 1. Challenge Overview

The challenge provided a PNG image that appeared to open normally but contained a password-protected ZIP archive appended after the PNG's legitimate `IEND` chunk.


## 2. Inspect the PNG

The file began with the standard PNG signature:

```text
89 50 4E 47 0D 0A 1A 0A
```

The PNG `IEND` chunk was:

```text
00 00 00 00 49 45 4E 44 AE 42 60 82
```

The `IEND` chunk ended at byte offset `111282`.

Immediately afterward were:

```text
50 4B 03 04
```

`50 4B 03 04` is the ZIP local-file header signature. This confirmed that a ZIP archive had been appended after the PNG.

## 3. Carve the ZIP

The ZIP was carved starting at byte offset `111282`:

```bash
dd if=panel_export.png of=carved.zip bs=1 skip=111282 status=progress
file carved.zip
```

The resulting file was identified as a ZIP archive using stored compression.

## 4. Inspect the ZIP

List the contents:

```bash
unzip -l carved.zip
```

The archive contained:

```text
inner_capture.png
```

with a size of `14613` bytes.

7-Zip showed:

```text
Encrypted = +
Method = ZipCrypto Store
CRC = B8FAB304
```


## 5. Known-Plaintext Attack

A PNG always begins with a predictable header. A 16-byte known plaintext was created:


Run:

```bash
bkcrack -C carved.zip -c inner_capture.png -p known.bin
```

The recovered keys were:

```text
9726ad7d  3df4c477  1fb6660e
```

## 6. Decrypt the Inner PNG

The recovered keys were used to decrypt the ZIP entry:

```bash
bkcrack -C carved.zip -c inner_capture.png   -k 9726ad7d 3df4c477 1fb6660e   -d inner_capture.png
```

The resulting `inner_capture.png` was a valid RGBA PNG, but visually appeared as colorful noise.

## 7. Extract the Alpha-Channel LSB Payload

Each pixel contains four channels:

```text
R G B A
```

The least-significant bit of every alpha value was extracted with:

```python
alpha & 1
```

The resulting bits were grouped into 8-bit bytes and decoded as ASCII.

The extraction script was:

```python
from PIL import Image

img = Image.open("inner_capture.png").convert("RGBA")

bits = [a & 1 for r, g, b, a in img.getdata()]

data = bytearray()

for i in range(0, len(bits) - 7, 8):
    byte = 0

    for bit in bits[i:i+8]:
        byte = (byte << 1) | bit

    data.append(byte)

print(data.decode("ascii", errors="replace"))
```

The output was:

```text
CSEMA{4lph4_ch4nn3l_n0b0dy_ch3cks}
```

## 8. Final Flag

```text
CSEMA{4lph4_ch4nn3l_n0b0dy_ch3cks}
```
## 9.Screenshots
![alt text](image.png)                      
![alt text](image-1.png)                    
![alt text](image-2.png)                    