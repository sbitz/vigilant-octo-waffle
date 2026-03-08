# Libfido2

Install should put fido.h in a system location so it can be included by other classes for compilation. 

## Next Steps

Mimic the `manifest.c` file to list authenticators over NFC or USB.

Compile pointing to the fido2 shared library 

```
gcc -lfido2 -I/usr/local/include -o main main.c
```
