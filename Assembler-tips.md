Tips about assembler stuff.

### Getting return address ( credits: Saml1er )

Declare `DWORD dwReturnAddress = 0;` outside function, then in `_asm` block add this code
```
push eax // save eax
mov eax, [esp + 4] // get return address
mov dwReturnAddress, eax
pop eax  // restore eax value
```
Now you can check from where gta function was called.