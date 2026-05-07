We can use any legi service to communicate from the malware to the C2

Our best friend in malware development stuff : https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc


Object Dumping command
```shell
objdump -x D hack.exe | less
```
DLLs always implied in malware dev
* kernel32.dll
* kernelbase.dll
* ntdl.dll

All windows internal function are generally flagged as malicious 
if a process is using them.

In order to be quick
compiling with go or rust or nimlang may help in bypassing security mesure

It is possible to run a shell code by remplacing the actual content of another process

Any legit tools can be used to extract informations
* like virustotal | discord ...

* every windows system are build to do networking stuff. So it is normal to see those things, so it is interesting to use them

Same CLSID for much windows version. It's the ID for the Disk Cleanup

All the windows internal application have registry entries

## Usefull links and tools
* Sockets: library: https://learn.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-socket
* pestudio
* https://cocomelonc.github.io/malware/2025/12/25/malware-tricks-55.html
* https://any.run/
* command strings can help look what is inside an executable file.
* https://cocomelonc.github.io/malware/2025/10/22/malware-tricks-53.html
* PE-Bear
* x64dbg
* https://j00ru.vexillium.org/syscalls/nt/64/
* https://github.com/klezVirus/SysWhispers3
* https://nostarch.com/blackhatgo
* https://github.com/cocomelonc/bsprishtina-2024-maldev-workshop
* https://github.com/cocomelonc/hack-process-hacker2/tree/main/build
* peekaboo.py
* DogeRAT - Control plane
* https://www.misp-project.org/openapi/#tag/Sharing-Groups
* https://learn.microsoft.com/en-us/windows/win32/api/memoryapi/nf-memoryapi-virtualalloc
* https://learn.microsoft.com/en-us/windows/win32/api/winsock2/nf-winsock2-socket
* https://any.run/
* https://klezvirus.github.io/posts/NoSysWhispers/
* https://github.com/klezVirus/SysWhispers3
* https://offsec.tools/tool/syswhispers
* https://github.com/MISP/MISP
* https://www.misp-project.org/download/
* https://malpedia.caad.fkie.fraunhofer.de/library
* https://github.com/cocomelonc/hack-process-hacker2/

qualcomm and xinos cpu on samsung are usually for 0 cliskcs
it's like a backdoor




## Need explanation
* how to allocated memory and passing shellcode
* A51 encryption algorithm
* How do you check the available dll. Or running memory stuff?
* What is a dropper? What is it's purpose?
* What is cache flashing processor?
* What is an asm file? is it assambler
* check winlogon in persitence method
* how to create windows service in powershell using sc
* NSO Group 