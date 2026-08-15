# Residual Silence — Writeup

## Solution

The characters do not look like normal Base64 or hexadecimal. However, they fit the Base92 character set.Decoding the string as Base92 gives:
```text
46ZIDZ5SQDT3DLPHWCY6PMNZ46YZFZ5RXHT3FAHHWG66PMF346YYDZ5QWDT3BNHHWCX6PMML46YY3Z5RXXT3BK7HWKD6PMMN46ZIFZ5RX7T3FB7HWGU6PMUD46Y2RZ5RQHT3DAXHWC2OPMFP46YYXZ5RRXT3DPPHWKB6PMMP46YYJZ5QWTT3FAXHWGY6PMNI46YLJZ5RVPT3BMPHWGYQ====
```
This immediately looks like Base32 because it uses the Base32 alphabet and ends with padding.So the next layer is Base32.Decode the result as Base32.The output is Unicode text made mostly of CJK characters:
```text
粁粀籭簱籹籒籹粀籽簻籁簰簴簯籋籍籽簫粇籍粂籿粇籩粃籨籁籂簴簯籋籍籽粃籏籄簴粂籱籨簴籫簱籱
```
This points to ROT8000.ROT8000 is similar in idea to ROT13, but it works with Unicode characters.Applying ROT8000 to the CJK text gives:
```text
xwd(pIpwt28'+&BDt"~Dyv~`z_89+&BDtzF;+yh_+b(h
```
Now the result is normal printable ASCII.The next transformation is ROT47.Apply ROT47:
```text
xwd(pIpwt28'+&BDt"~Dyv~`z_89+&BDtzF;+yh_+b(h
```
becomes:

```text
IH5WAxAHEagVZUqsEQOsJGO1K0ghZUqsEKujZJ90Z3W9
```
This looks like Base64 because it only contains Base64-compatible characters.However, directly decoding it as Base64 gives meaningless binary data.Apply ROT13 to the Base64-looking string:
```text
IH5WAxAHEagVZUqsEQOsJGO1K0ghZUqsEKujZJ90Z3W9
```
becomes:
```text
VU5JNkNURntIMHdfRDBfWTB1X0tuMHdfRXhwMW90M3J9
```
Now the Base64 structure is confirmed.Finally, decode:
```text
VU5JNkNURntIMHdfRDBfWTB1X0tuMHdfRXhwMW90M3J9
```
The result is:
```text
UNI6CTF{H0w_D0_Y0u_Kn0w_Exp1ot3r}
```
