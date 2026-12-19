## Part I: Creating a Music Server

### Overview
I'm recycling an old Asus laptop with 1TB of HD space. This laptop will run Proxmox. For the music server, I'll create a VM with Podman, and the container will run Navidrome. I'll use Tailscale to enable my other devices -- and my family members -- to access easily using a Subsonic-compatible app.

#### Proxmox Installation
1. Download the Proxmox VE ISO. Use `dd` to write it to a USB drive. Use `lsblk` to identify the correct device.
2. Ensure virtualization is turned on in BIOS.
3. Confirm a wired ethernet port or acquire a USB ethernet adapter.
4. Boot into the installer and begin installation using a fixed IP.
5. Access Proxmox from the browser on another machine by pointing at the fixed IP, port 8006. In the web UI, turn off the enterprise (paid) repo by accessing the node -> Updates -> Repositories. Disable the enterprise pointers and add the No Subscription repos.
6. From console, run `apt update && apt full-upgrade` to ensure everything is updated.
7. Double check that the install completed with `dpkg --audit`. This should return nothing.

#### Keeping it running
To ensure I can close the lid and not shut down the server, I did the following:
` mkdir -p /etc/systemd/logind.conf.d`
`cat > /etc/systemd/logind.conf.d/lid.conf <<'EOF'`
`[Login]`
`HandleLidSwitch=ignore`
`HandleLidSwitchExternalPower=ignore`
`HandleLidSwitchDocked=ignore`
`EOF
`systemctl restart systemd-logind `

To have the screen blank after 60 seconds (to avoid heat generation):
in /etc/default/grub, add `consoleblank=60` to the GRUB_CMDLINE_LINUX_DEFAULT line.

Also, ensure the battery isn't going to wear by putting a charge limit in BIOS/UEFI.

#### VM Setup
1. Retrieve the ISO: In Proxmox, click on the node -> local -> ISO images -> Download from URL. Supply the URL for the preferred distro. Click Query URL and download.
2. Create the VM. I used 2 cores (host), 4MB memory, one 32GB system disk, and 150GB music disk. Supply the correct distro. Keep defaults for the system, but check Qemu Agent. Check Discard and SSD emulation on the system drive. Establish vmbr0, VirtIO for network. This should be the default. Finish but do not start the VM yet. Go to Hardware -> Add -> Hard Disk. Set this to 150GB on local-lvm with Discard and SSD emulation checked.
3. Start the VM and open the console.
4. Install the distro with most of the defaults. **Leave the root password blank.** This will give the regular user account sudo access. Use entire disk for partitioning the system disk. Uncheck desktop environments and GNOME, check SSH server and standard system utilities.
5. On reboot, log in at the console and run `ip-br addr` to get the VM's IP address, which you can use to SSH into the VM.

#### Podman Setup
1. Over SSH:
`sudo apt update && sudo apt install -y qemu-guest-agent podman`
`sudo systemctl enable --now qemu-guest-agent`
2. Use `lsblk` to ensure the music disk is correct (assuming sdb going forward).
3. Format and mount the music disk:
`sudo mkfs.ext4 -L music /dev/sdb`
`sudo mkdir -p /srv/music`
`echo 'LABEL=music /srv/music ext4 defaults 0 2' | sudo tee -a /etc/fstab`
`sudo systemctl daemon-reload && sudo mount -a`
`sudo chown $USER:$USER /srv/music`
`df -h /srv/music  #this should show 150GB`

#### Navidrome Setup
Using Podman Quadlet to ensure systemd restarts this service:
`mkdir -p ~/navidrome/data ~/.config/containers/systemd`
`vi ~/.config/containers/systemd/navidrome.container`

Add this to the navidrome.container file:
` [Unit]`
`Description=Navidrome music server`

`[Container]`
`Image=docker.io/deluan/navidrome:latest`
`PublishPort=4533:4533`
`Volume=/srv/music:/music:ro`
`Volume=%h/navidrome/data:/data`
`Environment=ND_SCANSCHEDULE=1h`

`[Service]`
`Restart=always`

`[Install]`
`WantedBy=default.target `

Then reload:
`systemctl --user daemon-reload`
`systemctl --user start navidrome`
`loginctl enable-linger $USER`
`systemctl --user status navidrome `

The response should confirm the service is running.

To access, in the browser navigate to the VM IP address at port 4533. The first account created becomes the admin account.

#### Load the music drive with your beats and jams and such
1. Because I downloaded my music from YouTube, I first needed to use MusicBrainz Picard to try to unmangle titles and tags. It went...well enough.
2. Change ownership of the music drive so the user can write to it: `sudo chown $USER:$USER /the/mount/path`
3. Once the files have been processed by Picard, use `rsync` to move the files to the music drive. Navidrome won't see the music until a scan, but you can start a scan by starting one in the top right menu: Activity -> circling arrows
4. Restarting the container will also start a new scan.

#### Tailscale Time
1. Install a subsonic-compatible app on your device.
2. Install Tailscale on your device.
3. On the music server (using ssh) container:
`curl -fsSL https://tailscale.com/install.sh | sh`
`sudo tailscale up`
`tailscale ip -4 #to see the IP address assigned`
`sudo tailscale serve --bg 4533 #to enable TLS`
4. Once you've accessed the Tailscale website with the same account, the device will be able to access the server's music files. Use the URL provided by Tailscale in the music app on your device to start streaming from your server.
