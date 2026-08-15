# Invisible Ink — PDF Forensics

## Challenge

**Title:** Invisible Ink  
**File:** `compliance_report.pdf`

The challenge is a PDF created using **ReportLab + pikepdf**. 
---

## Solution


A PDF viewer/text extractor reveals another string:

```text
CSEMA{wh1t3_t3xt_1s_n07_1t}
```

At first this looks like the flag.

However, this turns out to be a **fake/decoy flag**. The challenge is not solved simply by changing the text colour.

This is an important clue:

```text
CSEMA{wh1t3_t3xt_1s_n07_1t}
                 ^
                 |
             decoy
```

The wording itself suggests that **white text is not the intended solution**.


Instead of treating the PDF only as a visual document, inspect its raw contents.

Run:

```bash
strings -a -t d compliance_report.pdf
```

The `-t d` option is particularly useful because it prints the **decimal byte offset** of every extracted string.


This produces the important entries:

```text
408   << /Contents 5 0 R /MediaBox [ 0 0 612 792 ] /Parent 3 0 R /Resources << /CSEMFragments [ 6 0 R 7 0 R 8 0 R 9 0 R 10 0 R 11 0 R ] ...

905   << /Note (device audit fragment) /SegC (CSEMA{) >>

971   << /Note (device audit fragment) /SegF (0ffs3t) >>

1037  << /Note (device audit fragment) /SegA (_0rd3r) >>

1103  << /Note (device audit fragment) /SegD (_n0t_0) >>

1170  << /Note (device audit fragment) /SegB (bj3ct_) >>

1237  << /Note (device audit fragment) /SegE (0rd3r}) >>
```

The offsets are the key discovery.Combining them gave us the final flag             

# Screenshots

![alt text](image-3.png)                  
![alt text](image-4.png)


