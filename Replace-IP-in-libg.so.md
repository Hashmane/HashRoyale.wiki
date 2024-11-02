1. Create your own domain (for example, on [noip.com](https://noip.com/))
2. Decompile the RetroRoyale APK
3. Locate the file libg.so at the path _lib/armeabi-v7a/libg.so_
4. Open the file with a hex editor (such as WinHex)
5. Find the line _cluster.retroroyale.xyz_ and replace it with your domain
6. Do the same with the file libg.so in the folder _lib/x86/libg.so_.