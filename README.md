# Active Directory Enterprise Lab

A hands-on Windows Server 2022 lab demonstrating a small on-premises domain environment with Active Directory, DNS, DHCP, RRAS/NAT, a Windows client and PowerShell-based user provisioning.

> **Project type:** Independent educational lab. This is a learning environment, not a production deployment.

## What this demonstrates

- Installed and promoted Windows Server 2022 as a domain controller.
- Configured AD-integrated DNS and a DHCP scope for an internal subnet.
- Configured RRAS/NAT for outbound connectivity from the lab network.
- Provisioned **100 test user accounts** with a PowerShell script.
- Joined a Windows client to the domain and verified network/domain connectivity.

## Architecture

![Active Directory lab architecture](diagram/diagram.png)

The domain controller provides AD DS, DNS and DHCP for the isolated client subnet. RRAS/NAT enables the lab client to reach external networks.

## Lab configuration

| Setting | Value |
| --- | --- |
| Domain | `mydomain.com` |
| Domain controller | `172.16.0.1` |
| DHCP range | `172.16.0.100–172.16.0.200` |
| Subnet mask | `255.255.255.0` |
| Client gateway and DNS | `172.16.0.1` |
| Virtualization | VirtualBox / Hyper-V |

These are private lab values. Recreate them only in an isolated network you control.

## Build and verification walkthrough

1. Assign a static address to the internal server interface.
2. Install AD DS and promote the server to create the lab domain.
3. Configure DNS and install DHCP.
4. Create a DHCP scope and set the gateway and DNS options.
5. Configure RRAS/NAT for the lab's internal network.
6. Provision test accounts with the PowerShell workflow.
7. Start a Windows client, confirm DHCP settings, join the domain and verify the computer object.

Screenshots documenting the build are in [`screenshots/`](screenshots/).

## Technical skills

Windows Server 2022 · AD DS · DNS · DHCP · RRAS/NAT · PowerShell · Virtualization · Domain-joined Windows clients

## Security and production notes

This lab combines domain controller and routing roles to keep the learning setup compact. A production design should separate infrastructure roles where appropriate and apply organization-specific security controls, backups, monitoring and change management. Use only synthetic accounts and credentials in a lab.

## Attribution

The bulk user-creation exercise was adapted for educational use from [Josh Madakor's AD PowerShell lab](https://github.com/joshmadakor1/AD_PS/blob/master/1_CREATE_USERS.ps1).

## Possible next steps

- Organize users and computers in OUs and apply Group Policy.
- Add a file server and test NTFS/share permissions.
- Add monitoring and document restore procedures.
