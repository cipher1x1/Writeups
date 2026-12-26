My current router, an Archer AX20 from TP-Link is great. But, unfortunately, it is getting quite old, doesn't receive security updates anymore and does not support VLANs or work as a Wireguard client.

## Why build my own instead of buying a new one?

I could buy a brand new one, but a router with all of the networking features I want or need is quite pricey and would place me in a similar situation with no security updates after some time, along with less control of what runs on the router. The solution? I can build my own.

### Upsides and downsides of custom network infrastructure
Overall, the main upsides of building your own router are:
* More control over what runs on your network, allowing for the installation of Intrusion Prevention Systems (IPS)
* Hardware tailored to your needs
* More modularity, if I want a new version of Wi-Fi, I can just upgrade the access point, if I need more ports, I just buy another switch.
* Consumer routers typically don't support VLANs outside of a normal network and a guest network. A custom router will provide that support, letting me place sketchier devices like smart TVs or android boxes (which have been known to be used by attackers to trojan horse onto a network) on their own VLAN, isolated from everything else.

However, there are downsides too.
* Because I am running this on Proxmox, if the server goes down, the router does too.
* Power usage is higher as I must run the server, along with the access point and managed switches
* If you don't understand networking very well, you might have some trouble with setup and maintenance.

If these downsides push you away, or you just don't want to deal with networking, sticking with the gateway provided by your ISP or a standard home router may be a better fit.

## Planning

<img src="img/04-Router-build-img/purchased-equipment.jpg" alt="An image of various networking equipment I purchased"  width="260">

After some research, I purchased all of the parts I needed. There's a few reasons as to why I picked these parts, which I will list below.

* Ethernet Card (Intel i-226v)
	* My Proxmox machine only has one NIC, meaning all of the traffic would go through one port, essentially creating a single point of failure. Having a standalone ethernet card would let me use it as a WAN port and then have the onboard NIC for LAN.
	* I selected an Intel i-226v as it was affordable, gave 2.5 GbE performance and only used about 1.3 watts of power. The popularity of the card for these reasons is another reason why I selected it, as I was less likely to run into driver issues on Proxmox.
* Omada 7
	* I needed an access point that was reliable, not too pricey and was fairly up to date. While my old router could have been used as one (and I would recommend most people do), it didn't support VLANs and I wanted to upgrade from Wi-Fi 6 to Wi-Fi 7 while I had the chance to.
* 2x TP-Link TL-SG108E Smart Switches
	* My router will only have 2 ports, so I need a switch for all the other devices for my lab. I also have a bunch of devices I would rather have on ethernet instead of Wi-Fi in the other room, such as my PS5 and desktop PC, which is where the other switch comes in.
* 2x8 GB RAM (DDR4 SODIMM)
	* I needed more RAM for other projects in the future, and with predictions of RAM going even higher in price than it already is, I bit the bullet and decided to just buy now.
* Various Ethernet (specifically CAT6) Cables
	* I don't think I have to explain this one. Wired devices need a wired connection.

Additionally, this isn't a thing I bought for this, but I do have a laptop (Thinkpad T14 Gen 2 AMD) with an onboard RJ45 port. I would recommend you have one too for something like this.





### Software used and why
There was 2 choices for router software, OPNsense and OpenWRT.

I went with OPNsense as it has a more polished UI, stronger x86-64 support and a deeper firewall with Suricata IDS/IPS support built-in. The downside of this is that it uses more RAM and power than OpenWRT.

(also, buying a consumer router and flashing it with OpenWRT is also another great option as opposed to building your own router, but you are usually have to deal with community implementations for things like drivers or hardware as opposed to something like OPNSense which is often deployed across commercial networks)


### Threat Modeling
Before we even touch those shiny new components, we have to plan ahead. What can go wrong and how can we prevent or minimize the risk?

Calling back to the second writeup on threat modeling, let's use the core four.

| #   | Question                                       | Example                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| --- | ---------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1   | What are we building?                          | Custom network infrastructure, specifically a router virtual machine running OPNsense on Proxmox                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| 2   | What could go wrong?                           | **Lateral Movement**: An attacker obtains access via a vulnerable IoT or user device, pivoting to sensitive machines.<br><br>**Unauthorized Wi-Fi usage**: An attacker cracks the Wi-Fi password or reaches the router management page over the network<br><br>**Hypervisor Compromise**: KVM is exploited resulting in a VM escape, or a misconfigured virtual bridge leaks traffic between our VLANs.<br><br>**Environmental Threats**: A flood, power surge or dust renders the host inoperable, causing downtime or the destruction of the host.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
| 3   | How can we prevent the "wrong" from happening? | **Network Segmentation**: Isolate our devices based on trust-level (such as Management, Services, Guest and Main) with strict permissions. If something doesn't need a permission, it does not get that permission.<br><br>**Harden access**: Enforce our Wi-Fi with a strong passphrase while making sure it is on WPA3 (currently the strongest Wi-Fi encryption avaliable), keep the Proxmox dashboard and router management dashboard restricted to the management VLAN, disable unused services and ports and require a VPN for remote access.<br><br>**Reduce attack surface**: Routinely patch and audit devices, decommission or remove unused network hardware or services running, apply updates when one is available for the AP, OPNsense or Proxmox.<br><br>**Protect the hardware and the data on it**: Use the 3-2-1 backup method for any critical data, routinely snapshot the router VM to roll back any faulty updates, connect the host to a surge protected power bar that follows UL 1449 and is off of the floor, clean the fans every few months. |
| 4   | Did we do a good job?                          | Routinely check for updates, test restoring backups every 6 months and reassess the model as new devices or services are added. Additionally replace the surge protectors after a major surge occurs or 2-5 years have passed.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
### Physical Location and VLAN
Next, we will make a plan of our services, their VLANs and how things will connect. It'll give us a better idea of how to wire things up. I'll use draw.io for this, just like how I've used them for our previous writeup to show how attacks work.

#### Physical Location
<img src="img/04-Router-build-img/location-diagram.png" alt="A diagram of the location of my network devices">

I'll be having 2 cables from the server room to the other room, one for the modem and one between the switches. We don't have to worry about wireless devices physically because, well, they can move anywhere and aren't bound by cable lengths.

#### VLANs

| VLAN Name       | VLAN ID | Subnet         | Purpose                                                                                                                                                                                                          |
| --------------- | ------- | -------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Trusted/Main    | 10      | 172.16.10.0/24 | Trusted devices. Things like game consoles, personal computers, phones, etc                                                                                                                                      |
| Guest/Untrusted | 15      | 172.16.15.0/24 | Devices from people who come over. They can use the internet but can't access things in other VLANs such as VLAN 20 or VLAN 10.                                                                                  |
| Services        | 20      | 172.16.20.0/24 | Local services, such as Jellyfin, local LLM models and the NAS server                                                                                                                                            |
| Management      | 99      | 172.16.99.0/24 | Management dashboards, such as OPNsense, Proxmox and our smart switches. This will be whitelisted to only specific devices on VLAN 10. If someone doesn't need access to this VLAN, they won't get access to it. |

This will be my VLAN setup, things are cleanly isolated from each other and neatly organized. This also gives me room for a VLAN specific to IoT devices or a DMZ. I won't be adding those now as I do not own any IoT devices, nor run public services as of now, so creating them would just add unnecessary attack surface that could bite us later. 

## Installing hardware and software
After our threat model and planning on where things will physically go, its time to get to work!
### Host machine
We'll setup our host machine and the router VM before we wire anything up.
#### Hardware
I just need to install our network card and the extra RAM. Not too difficult and takes about 5 minutes to do. My network card uses only about 1.3w of power, so PCI-E cables aren't needed, and I just slot in the ram.

Next, I need to ensure that everything is running and properly recognized by Proxmox, so I will enter my credentials, enter the code generated by Google Authenticator, login and run some commands to do so.

```
root@proxmox:~# free -g
               total        used        free      shared  buff/cache   available
Mem:              31           4          23           0           3          26
Swap:              7           0           7
```

The `free` command shows me that the extra 16 GB of RAM is infact recognized and being utilized by the kernel.

```
root@proxmox:~# lspci | grep "Ethernet"
00:1f.6 Ethernet controller: Intel Corporation Ethernet Connection (2) I219-V (rev 31)
05:00.0 Ethernet controller: Intel Corporation Ethernet Controller I226-V (rev 04)
```

And `lspci` is showing that both our onboard and PCI-E ethernet is operational!

#### Software
Next, we have to tell Proxmox "this bridge should be VLAN aware." You can just do this by going to the network settings, editing the already-created bridge (titled `vmbr0` in my case) and clicking the checkbox that says "VLAN aware".

After that, we'll create a new bridge called `vmbr1`. We will bind it to our i226-v PCI-E network card and give it no IP address, it does not need to be VLAN aware since it is connecting to our modem.

Once we do that, we'll nab the ISO from OPNsense's website (opnsense.org).

##### Checking the checksum
To prevent any other issues, make sure you check the checksum and see if it matches on the website. It'll tell us that our image isn't corrupted and takes less than 2 seconds to do.

For Linux machines: `sha256sum /path/to/file`

For Windows: Open Powershell and run `Get-FileHash C:\path\to\file.exe -Algorithm SHA256`

When that's finished, upload it to Proxmox.

### OPNsense install
I'm going to allocate 8 GB of RAM and about 40 GB of SSD storage. More than enough for what I need. I'll also allocate ***both*** bridges to the VM, noting down their MAC addresses. 

Afterwards, I'll start the VM.
For me, it stated that the default interfaces aren't found, so I'll press a key and start manual assignment.

It will ask you if you want LAGGs, because I only have 2 ports doing different jobs, I do not need LAGGs so I will decline to configure it.
It will then ask us if we want VLANs now. I would prefer to configure it later on in the web UI so I will also decline here.


Next, it will ask for our WAN and LAN interface, look at the MAC addresses you noted down and assign them so `vmbr1` on the host is WAN and `vmbr0` is LAN.


<img src="img/04-Router-build-img/opnsense-live-login.png">

Once it's fully booted, it will ask us if we want to continue to live mode or install it. We want to install it, so we will login as the `installer` user, with the password "opnsense".

Go through the installer, configure everything here to your liking.

#### Post installation
Once I've installed everything, I'll reboot the VM and login as root, change the IP to `192.168.1.1` to `192.168.1.254` to avoid conflicts with my current router (You can accomplish this by selecting "set interface IP address".


Then, we'll visit the IP in our browser.

<img src="img/04-Router-build-img/opnsense-login.png">

We'll login from there, change the root passphrase from `opnsense` to something strong and go through the wizard and configure everything, disabling WAN and LAN DHCP for now.

#### Creating VLANs
Now for the fun part. First, we have to create the VLAN devices; which can be done by going to `interfaces -> devices -> vlan` on the sidebar

<img src="img/04-Router-build-img/opnsense-devices-vlan.png">

Next, for each VLAN, hit the orange plus icon, set the parent to your LAN port and set the tag as needed

<img src="img/04-Router-build-img/vlan-interfaces.png">

Afterwards, head to `Interfaces -> Assignments` and assign each VLAN device a new interface and click apply. Once that's done, you'll have to go into each device on the sidebar, enable the interface and assign a static IPv4 address. You can also configure an IPv6 address if you want to as well, but I won't.
#### DHCP Settings
Now that we have everything assigned, we need to setup DHCP for our trusted and untrusted VLANs. (You can also set it up for the management and services vlan, but there's really no reason to with those as new devices won't be constantly added.)

<img src="img/04-Router-build-img/dhcp-settings.png">


I gave the trusted vlan a smaller dhcp pool because there's some devices such as game consoles and my desktop PC that I would prefer to have a set static IP on, while the untrusted VLAN won't really have any permanent devices so it has no reason to have any room for static devices.


#### Firewall
This is the most important part of this. Our firewall.

##### Aliasing private networks
First, let's alias all of the RFC 1918 private networks, to ensure nothing gets through. We can do that by going to `Firewall -> Aliases`. Click the plus, name the alias to `RFC1918_Private`, change the type to `Network(s)` and set the content to `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.

This alias covers the private networks in RFC 1918.

##### Rules
<img src="img/04-Router-build-img/opnsense-firewall.png">

For our rules, they're pretty simple
* **VLAN 10 / Trusted**
	* Pass, protocol TCP/UDP, source: TrustedVLAN network, dest: This firewall, port: 53 (Allows us to use DNS)
	* Pass, protocol: any, source: TrustedVLAN net, dest: Services net, port: any (Allows us to access our services VLAN)
	* Pass, protocol: TCP, source, TrustedVLAN net, dest: management net, port: any (Allows us to access our management vlan. Remember to change this to be specific devices in vlan 10 instead of the whole vlan once we see things are set up.)
	* Block, Protocol: any, from TrustedVLAN to RFC1918_Private (Blocks access to Guest or any other subnets unless specified like above)
	* Pass, any, from trusted vlan net to any (allows internet)
* **VLAN 15 / Untrusted** 
	* Allow 53 TCP/UDP from Untrusted to this firewall (allows DNS)
	* Block all protocols from Untrusted to this firewall (blocks any other connections except DNS)
	* Allow any protocol from untrusted to any (allows internet)
* **VLAN 20 / Services**
	(Due to our rule in trusted, VLAN 20 can automatically respond to requests from vlan 10)
	* Allow 53 TCP/UDP from services to this firewall (dns)
	* Block all protocols from services to this firewall (blocks opnsense webui and ssh)
	* Block from services to RFC1918_Private (prevents connecting to other vlans unless specified)
	* Allow any protocol from services to any (internet, for updates)
* **VLAN 99 / Management**
	* Pass all protocols from management net to any (allows internet for updates)

This sounds like a lot, but basically:
* VLAN 10 can access DNS, services VLAN, management VLAN (we will make management a whitelist once cutover is complete) and the internet, while blocking other subnets that arent specified
* VLAN 15 can access only DNS and internet
* VLAN 20 can only respond to requests from other vlans, not initiate them itself, access DNS and the internet
* VLAN 99 can access internet.

### Cutting over from old to new network
Now that we have set everything up, create a snapshot in proxmox so we can revert back if we mess something up on the router VM.

After that, we'll move proxmox over to vlan 99.

<img src="img/04-Router-build-img/blank-vmbr0.png">

Make sure vmbr0 is vlan aware, but leave IPv4/CIDR and Gateway completely blank. Next, click create, then Linux VLAN.

<img src="img/04-Router-build-img/proxmox-vlan.png">

Set the name to your LAN bridge with .99 appended to it, IPv4/CIDR to what IP you want proxmox to be within the management vlan and set the gateway to the first IP in the vlan. Click create, then apply configuration.



### Wiring everything up
Now, because the switch is in the other room, I will be using my laptop for this part. I'll plug in my switch to the wall, plug my host machine into port 1 and my laptop into port 7.

#### Switch 1 (Server Room)
Since we don't have DHCP set up for vlan 99, the IP defaults to 192.168.0.1. As such, we modify our connection settings on our laptop to be in the same subnet.

<img src="img/04-Router-build-img/laptop-switch-setup-1.png">

Then, in our browser, we will visit the IP address of our switch.

<img src="img/04-Router-build-img/switch-login.png">

Once we login with `admin:admin`, it will prompt us to change the passphrase to something stronger, which I would advise doing.

After you change the login, be sure to disable the ports you won't be using. The chance of someone coming over and plugging a device in is incredibly small but it's a good habit to pick up.

<img src="img/04-Router-build-img/port-disable.png">

Afterwards, we will go into 802.1Q VLAN configuration, set our trunk ports (port 1 and port 8) to be tagged with all of our VLANs and port 7 (our laptop) to be untagged on VLAN 99. Make sure to go into the PVID settings and change port 7 to have PVID 99.

<img src="img/04-Router-build-img/switch-vlan-conf-1.png">

(Please note that this screenshot is taken before I mapped port 8 to all VLANs.)

This accomplishes two things:
* My laptop on port 7 connects directly to VLAN 99 using standard untagged frames, with the port's PVID set to 99 so incoming untagged traffic is placed into vlan 99 and outgoing frames have their tags stripped before reaching the laptop, as the laptop doesn't understand VLANs.
* The router connects to a port 1  so it can route traffic across all VLANs
* Port 8 lets us connect the second switch later and carry all VLANs between switches (including our second switch which we will setup later)

Next, we need to place the switch onto our management vlan. Pretty easy, just change the IP and gateway.

<img src="img/04-Router-build-img/switch-1-ip.png">

Then, if we want to check if things are running properly, we change our laptop to be on the same subnet and vlan as the switch, and check if proxmox, the router and the switch is working.

<img src="img/04-Router-build-img/laptop-switch-setup-2.png">

#### Switch 2 (Other Room)
It's basically the same as the other switch. Change your subnet to match then add all VLANs to be tagged under port 1, disable ports you don't need, for clients set them to the vlan you want but untagged and change PVID to reflect that, then change the IP.


Since we have everything up and running, you can go and update your switches and OPNsense if updates are available.


Since my PC is now connected, I can whitelist its IP to access VLAN 99 from VLAN 10.



#### Connecting to the Internet
Now that our local network is all wired up correctly and functional, let's enable the internet. Go to the OPNSense dashboard, then interfaces and then WAN. Enable the interface and edit it to reflect your ISP. For me, my ISP uses DHCP so I have no setup to do.

(Note: You may need to power-cycle your modem before internet works, as the old lease for your old router will likely still be in memory. Also good advice if you ran into any issues with previous steps, a power cycle usually fixes things.)

Once complete, you should be able to access the internet over ethernet! Congrats! The router is finished!

#### Wireless Connections
Well, we're not entirely done, yet. We still have to setup Wi-Fi on our Omada 7 AP.

First, on our server room switch, we will set port 7 to be tagged with vlan 10, 15, 99, set our PVID back to 1 for now. Then port 6 will use PVID 1 as well, so we may configure everything with our laptop.

We'll unbox it, plug it into the wall and then into port 7 on our switch.

Afterwards, switch the laptop subnet back to 192.168.0.0/24 like we did with the switch, set the gateway and DNS to 192.168.0.254 and visit 192.168.0.254 in the browser to access the AP management page.

It'll ask you to set a new admin login along with a 2.4 Ghz and 5 Ghz SSID and their passwords.

Once complete, login as admin and head to management and set the IP just like we did with our switches

<img src="img/04-Router-build-img/ap-ip.png">


By going to wireless, you can choose 2.4, 5g or MLO to decide if you want devices to automatically select the frequency or not. You can also set each SSID to be on it's own VLAN, in our case, VLAN 10 and 15.

Once set, use a cell phone or another device with Wi-Fi and internet should connect!

## Closing out
Now, I have built my own custom networking infrastructure! I'm really proud of how everything turned out, the internet is way snappier on here compared to my old router, my family also noticed the speed boost.

I really enjoy all of the features too, such as VLANs, as it lets me have more control over what certain devices can or cannot access.

Overall, it's faster, more secure, and I get bragging rights that I built my own router!
