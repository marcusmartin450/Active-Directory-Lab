# Build Guide

## Marcus Martin

### Active Directory Home Lab

The lab is one Windows Server 2022 domain controller (DC01) and one Windows 10 client (CLIENT01) in VirtualBox on an Intel Mac. The domain is `lab.local`.

*Steps:*

1. Install VirtualBox
    - `brew install --cask virtualbox`
    - Allow Oracle in System Settings > Privacy & Security if macOS blocks it

2. Download the ISOs
    - Windows Server 2022 evaluation from the Microsoft Evaluation Center
    - Windows 10 from Microsoft's Windows 10 download page

3. Create the DC01 VM
    - Type Windows 2022 (64-bit), 2048 MB RAM, 2 CPUs, 40 GB disk
    - Network adapter 1: NAT
    - Network adapter 2: Internal Network named `labnet`
    - Turn on Shared Clipboard and Drag'n'Drop

4. Create the CLIENT01 VM
    - Type Windows 10 (64-bit), 2048 MB RAM, 2 CPUs, 40 GB disk
    - Network adapter 1: Internal Network named `labnet` (nothing else)

5. Install Windows Server on DC01
    - Pick Windows Server 2022 Standard Evaluation (Desktop Experience)
    - Custom install onto the empty disk
    - Set the Administrator password (Windows requires a complex password)
    - Devices > Insert Guest Additions CD image, run the installer, restart

6. Set the DC01 network
    - Rename the NAT adapter `Internet` and the other one `Internal`
    - Internal: IP `172.16.0.1`, mask `255.255.255.0`, DNS `127.0.0.1`
    - Rename the server to DC01 and restart

7. Create the domain
    - Server Manager > Add Roles and Features > Active Directory Domain Services
    - Promote the server, add a new forest named `lab.local`
    - Set the recovery password and let it restart
    - Log in as `LAB\Administrator`

8. Install DHCP
    - Add the DHCP Server role and authorize it
    - New IPv4 scope `172.16.0.100` to `172.16.0.200`, mask `255.255.255.0`
    - Router and DNS server option: `172.16.0.1`, DNS domain `lab.local`

9. Set up NAT so the client can reach the internet
    - Add the Remote Access role with the Routing role service
    - Routing and Remote Access > Configure and Enable > NAT
    - Public interface: `Internet`, private interface: `Internal`
    - Add `8.8.8.8` as a DNS forwarder

10. Create OUs and users
    - Active Directory Users and Computers
    - OUs: LabUsers, LabComputers, IT
    - Add test users to LabUsers and an admin user in IT who is a member of Domain Admins

11. Install Windows 10 on CLIENT01
    - Pick Windows 10 Pro, "I don't have a product key"
    - "I don't have internet", then "Continue with limited setup"
    - Create a local user

12. Join the client to the domain
    - Check `ipconfig` shows a `172.16.0.x` address and `ping 8.8.8.8` works
    - System > Rename this PC (advanced) > Change > Member of Domain: `lab.local`
    - Sign in as a domain admin, restart
    - Log in on the client with a domain account (`LAB\username`)
