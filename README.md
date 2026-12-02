> **NOTE:** This README.md file should be placed at the **root of each of your main directory.**

# Active Directory Home Lab

## Marcus Martin

### Windows Server 2022 and Windows 10 in VirtualBox

*Lab Links:*

1. [Build Guide](docs/BUILD_GUIDE.md "Build guide")
    - Create two VirtualBox VMs on an internal network
    - Install Windows Server 2022 (Desktop Experience)
    - Install Windows 10 Pro

2. [Domain Controller](#domain-controller "Domain Controller")
    - Set a static IP and name the server DC01
    - Install AD DS and create the lab.local forest
    - Set up DHCP and NAT routing

3. [Users and OUs](#users-and-ous "Users and OUs")
    - Create OUs for users, computers and IT
    - Add 21 test users and an admin account

4. [Windows 10 Client](#windows-10-client "Windows 10 Client")
    - Get an IP from the DC's DHCP scope
    - Reach the internet through the DC
    - Join the domain

5. [Group Policy Wallpaper](#group-policy-wallpaper "Group Policy Wallpaper")
    - Share the wallpaper image from the DC
    - Create a GPO and link it to the user OUs

6. [DHCP Reservation, Lockout and Password Reset](#dhcp-reservation "Extra tasks")
    - Reserve an IP for the client
    - Lock and unlock an account
    - Reset a user's password

#### Lab Layout

| | DC01 | CLIENT01 |
|---|---|---|
| OS | Windows Server 2022 Eval | Windows 10 Pro |
| RAM / CPU / disk | 2 GB / 2 / 40 GB | 2 GB / 2 / 40 GB |
| Network 1 | NAT (internet) | Internal network `labnet` |
| Network 2 | Internal network `labnet`, `172.16.0.1` | |

Host machine: Intel Mac, 8 GB RAM, VirtualBox 7.2

## Domain Controller

#### Windows Server installed (Desktop Experience)
![Server Manager](img/01-dc01-server-manager.png)

#### Network adapters renamed, static IP `172.16.0.1`, server named DC01
![Static IP](img/02-dc01-static-ip.png)

#### AD DS installed and lab.local forest created
![Forest promotion](img/03-forest-promotion.png)

#### Server restarts as a domain controller, login now shows LAB\
![Domain login screen](img/04-domain-login-screen.png)

#### DHCP scope `172.16.0.100` to `172.16.0.200`, DNS and NAT working
![DHCP and NAT](img/05-dhcp-nat-verified.png)

## Users and OUs

- OUs: LabUsers, LabComputers, IT
- 21 test users in LabUsers
- `jadmin` in the IT OU, member of Domain Admins

![AD users, OUs and computers](img/06-ad-users-ous-computers.png)

## Windows 10 Client

#### Client gets `172.16.0.100` from the DC, reaches the internet and resolves lab.local
![Client network](img/07-client-dhcp-dns-internet.png)

#### Client joined to lab.local, DC found as DC01.lab.local
![Domain join](img/08-client-joined-domain.png)

#### Computer account is in the LabComputers OU
![CLIENT01 in LabComputers](img/09-client-in-labcomputers-ou.png)

Logged in on the client with the domain account `LAB\jadmin`.

## Group Policy Wallpaper

- Create a folder on the DC and share it as `\\DC01\Wallpaper`
- Create the GPO "Lab Wallpaper" (User Configuration > Desktop Wallpaper, style Fill)
- Link it to the LabUsers and IT OUs
- Sign out and back in on the client

#### GPO created and linked
![GPO linked](img/10-gpo-linked.png)

#### Wallpaper applied on the client
![Wallpaper applied](img/11-wallpaper-applied.png)

## DHCP Reservation

- Turn the client's lease into a reservation so it always gets `172.16.0.100`

![DHCP reservation](img/12-dhcp-reservation.png)

## Lock and Unlock an Account

- Set the lockout policy to 3 bad attempts for 30 minutes
- Enter a wrong password for `ekim` until the account locks
- Unlock it with `Unlock-ADAccount`

![Lockout and unlock](img/13-lockout-unlock.png)

## Reset a User's Password

- Reset the password for `zstone`
- Force a password change at next logon

![Password reset](img/14-password-reset.png)
