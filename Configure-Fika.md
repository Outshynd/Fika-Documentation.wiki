# Getting started

Before continuing, make sure: 
- You have followed **all** the steps in "Installing Fika."
- You can start the game and reach the main menu.
- You can see the Fika watermark in the bottom-left corner.

## Hosting or joining?

It is important to determine whether you want to host your own server or join someone else's.

- If you're hosting a server, click here.
- If you're joining a server, click here.

# Hosting server

This section is dedicated for setting up SPT/Fika for hosting. There are different ways to allow players to join your server. Please read the different sections below to determine which method you will be using.

> [!IMPORTANT]
> Please note that there is some technical knowledge required to achieve this. If you absolutely have no experience, you will have a hard time. Our Discord provides support in such cases.

## Port forwarding (preferred)

Port forwarding is a router feature to allow external traffic (from your public IP) to access a certain port on a certain device in your local network. It is done inside your router's configuration interface, generally accessible by typing the gateway IP in your browser. Since the menu differs from one router to another, you should google how to do port forwarding for your specific router model first.

> [!CAUTION]
> Not all ISP allows port forwarding. If you find yourself unable to port forward, you can rent a VPS to host your backend server or alternatively, use a VPN (ZeroTier, Radmin, Playit.gg, etc.). Free VPNs are known to cause performance or connectivity problems, so use at your own risk.

### Router configuration

- Go in your router's configuration interface
- Access the port forward menu
- Port forward the following ports to your computer:
  - 6969 TCP (SPT backend server)
  - 25565 UDP (Fika in-game networking)

### SPT/Fika configuration

- Navigate to your `<SPT Folder>\SPT_Data\Server\configs` and open `http.json`
- Change `ip` to `0.0.0.0`
- Change `backendIp` to your [WAN IP](https://ipv4.icanhazip.com/)
- Save the file and close it

### Windows Firewall

You will need to configure the Windows Firewall to allow inbound traffic to the port 6969 TCP and 25565 UDP. If you don't know how, you can use [FikaUtils](https://github.com/Lacyway/FikaUtils/releases/latest).

## VPN
Virtual Private Network (VPN) allows you to be part of the same network through a public centralized server. You can either set up your own, or use a VPN service such as RAdmin, ZeroTier, Playit.gg, etc. This is only recommended as a last resort option if you find yourself unable to use any of the other hosting methods.

> [!CAUTION]
> Free VPNs services are known to cause performance or connectivity problems, so use at your own risk. The officially supported way of playing Fika is with port forwarding. We will not provide support for issues caused by VPN services.

### Installing the VPN client

- Navigate to the VPN website and install their client
- Reboot your computer
- Take note of your VPN IP, which is generally shown in the VPS client interface. We will need it in the following steps.

### SPT/Fika configuration

- Navigate to your `<SPT Folder>\SPT_Data\Server\configs` and open `http.json`
- Change `ip` to `your_vpn_ip`
- Change `backendIp` to `your_vpn_ip`
- Save the file and close it

### Windows Firewall

You will need to configure the Windows Firewall to allow inbound traffic to the port 6969 TCP and 25565 UDP. If you don't know how, you can use [FikaUtils](https://github.com/Lacyway/FikaUtils/releases/latest).

## Playit.gg

> [!WARNING]
> This is not officially supported by Fika. No support will be provided.

[Playit.gg](https://playit.gg/) is a proxy that makes it possible to host servers without having to port forward, by relaying the game traffic over one of their datacenters. [This guide](https://discuss.playit.gg/t/setup-an-escape-from-tarkov-multiplayer-server-with-spt-fika/3352) will teach you how to use Playit.gg to host a SPT/Fika Server. Editing your http.json is not required.

## Advanced methods

This section is dedicated for advanced users with proper networking knowledge. Do not attempt if you are not an advanced user.

### UPnP
UPnP is a feature that allows Fika to request the router to open ports, specifically the 25565 UDP port (for in-game networking). However, this does not open the 6969 port (SPT server). Therefore, the SPT server must be hosted on a public server (VPS, bare metal, etc). You can then host your raid on your computer and UPnP will open the necessary port for other players to join your raid.

To enable this feature, press the "F12" hotkey while in-game to bring up the configuration manager. Then navigate to Fika.Core, find the UPnP setting and enable it.

### Nat Punching
Nat Punching is a NAT traversal technique used to establish communication between restricted NAT clients. By connecting to a public server, a temporary public port is opened on the client's router. This port will then be shared to all the clients attempting to connect.

This method can only work if your router NAT type is Fullcone and your SPT server is hosted on a public server and reachable by all clients (VPS, bare metal, etc).

<MORE INFO TO COME>