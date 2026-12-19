# Initial Setup
12/9/2026 Plan:
  * Turn on virtualization in BIOS
  * Install proxmox on HD
  * Format external drive for file store
  * Assign fixed IP
  * Try not to cuss too much
 
Reality:
  * I did much more than the intitial setup. Once I got going, I just kept going.
  * Not much cussing, all things considered. Some issues with my knowledge of my own damned system.
  * Also, my lack of hardware and networking awareness has been keen, but googles and Claude to the rescue!

Lessons Learned:
  * What went wrong: after boot, when the installer launched, it would no longer access the USB stick. Solution: move the USB stick to another port.
  * What went wrong: Installer stalled at 3%: Creating LVs. Solution: I left it running for about 10 minutes to ensure it was truly stuck, even though it seemed clear very early it must be. On reboot, it became clear the installation actually finished despite the locked UI. 
  * What went wrong: Oops, I didn't confirm onboard ethernet and had to get a hold of a USB ethernet adapter.

Because I installed Proxmox with its only identifiable network connector being wifi, I had to edit the /etc/network/interfaces file to ensure it was looking at the USB adapter rather than wifi.
