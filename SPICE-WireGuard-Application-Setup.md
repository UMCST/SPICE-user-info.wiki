### Linux:
   - Decrypt .gpg file with `gpg <filename>`
   - Install [wireguard](https://www.wireguard.com/install/) and put the decrypted config file under **/etc/wireguard/**
   - Rename the file so it is less than 15 characters long
   - Run `sudo wg-quick up <config file name without .conf>` to connect to the VPN and `sudo wg-quick down <config file name without .conf>` to disconnect

----

### Windows: 
   - Decrypt .gpg file with a tool like git bash`(gpg -d)` or [GPG4Win](https://gpg4win.org/download.html)
   - Install [wireguard](https://www.wireguard.com/install/)
   - Should be pretty simple from there: [How To Install WireGuard On Windows | by Ryan Geddes](https://medium.com/@rgeddes/how-to-install-wireguard-on-windows-fb43bee93981)

----

### Mac:
   - Install gpg at [gnupg.org](https://gnupg.org/download/) under “GnuPG Binary Releases” for OSX
   - Decrypt .gpg file with `gpg <filename>` or through the GUI
   - Install [Wireguard](https://apps.apple.com/us/app/wireguard/id1441195209)
   - Follow the same GUI Instructions from [How To Install WireGuard On Windows | by Ryan Geddes](https://medium.com/@rgeddes/how-to-install-wireguard-on-windows-fb43bee93981)
