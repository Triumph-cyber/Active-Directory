#Active Directory

##Domain Join Troubleshooting & Resolution


##Lab Objective

The goal of this lab was to:
- Create an Active Directory domain.
- Configure a new Windows 10 virtual machine for a user acount.
- Join the user virtual machine to the domain.
- Troubleshoot and resolve domain connectivity issues.


## Lab Environment
- Hypervisor: Oracle VirtualBox
- Domain Controller OS: Windows Server (AD DS + DNS installed)
- Client OS: Windows 10 Pro
- Domain Name: [triumph.com](http://triumph.com/)
- Network Type: Internal Network (VirtualBox)


## Initial Setup

A Domain Controller was already configured with:
- Active Directory Domain Services
- DNS Server role
- Domain name [triumph.com](http://triumph.com/)

A new Windows 10 virtual machine was created to simulate a user workstation.
The objective was to join this user VM to the existing domain.

## Problem Encountered

When attempting to join the user VM to the domain, the following error occurred:

“An Active Directory Domain Controller (AD DC) for the domain ‘[triumph.com](http://triumph.com/)’ could not be contacted.”


Multiple attempts were made to join the domain, but each attempt failed with the same error. 

Initial Troubleshooting Steps

The following troubleshooting steps were performed:

1. Network Connectivity Check
- I first verified that both the Domain Controller and the user VM were connected to the same VirtualBox Internal Network.
- Next, i confirmed the IP address of both machines using;

```powershell
ipconfig
```

- Verified that the user VM could successfully ping the Domain Controller but the reverse proved futile.

This confirmed that basic network connectivity was working.

1. Network adapter verification
- As part of troubleshooting, the network configuration in VirtualBox was reviewed to ensure both virtual machines were on the same network segment.

The following actions were taken:

- The Domain Controller VM (Windows Server) network adapter was configured to use Host-Only Adapter.
- The User Workstation VM (Windows 10) network adapter was also configured to use Host-Only Adapter.

This ensured that both machines were placed on the same isolated virtual network and could communicate directly with each other.

Despite this, the domain join continued to fail.

## Root Cause Analysis

After further investigation, it was discovered that the domain join failures were caused by a misidentification of the Domain Controller within the lab environment.

At the time of configuration, there were multiple Windows virtual machines running, including:
- A Windows Server VM intended to function as the Domain Controller
- Another Windows VM used for general testing

The Domain Controller was mistakenly assumed to be the other Windows virtual machine rather than the Windows Server hosting Active Directory Domain Services and DNS. As a result, the IP address of the non–Domain Controller Windows VM was configured as the DNS server on the user workstation.

Although this IP address was reachable and network connectivity appeared functional, the machine did not host Active Directory or DNS services. Consequently, DNS queries for the domain [triumph.com](http://triumph.com/) were being sent to a system that could not resolve the domain or provide Active Directory service records.

This misconfiguration caused repeated domain join attempts to fail with the error:

“An Active Directory Domain Controller (AD DC) for the domain ‘[triumph.com](http://triumph.com/)’ could not be contacted.”

The issue persisted even after confirming that:
- All virtual machines were attached to the same Host-Only network adapter
- The user workstation could successfully ping the Domain Controller

This demonstrated that basic IP connectivity alone was insufficient and that correct DNS configuration, specifically pointing to the actual Domain Controller (Windows Server), was required for successful domain discovery.

## Resolution

The issue was resolved by:
- Verifying which virtual machine had Active Directory Domain Services and DNS installed
- Identifying the correct IPv4 address of the Windows Server acting as the Domain Controller again using;

```powershell
ipconfig
```

- Updating the user workstation’s DNS settings to use the Windows Server’s IP address
- Flushing the DNS cache

```powershell
ipconfig /flushdns
```

Once DNS queries were correctly directed to the Windows Server, the domain [triumph.com](http://triumph.com/) resolved successfully, and the user workstation was able to locate the Domain Controller and join the domain without further errors.

## Key Lessons Learned
- Active Directory is DNS-dependent.
- Successful ping does not guarantee domain join capability.
- Using an incorrect DNS IP address will prevent a domain controller from being discovered.
- Always verify DNS settings before attempting to join a domain.

## Skills Demonstrated
- Active Directory fundamentals
- DNS troubleshooting
- Windows networking
- VirtualBox lab configuration
- Problem analysis and resolution
- Technical documentation

## Final Notes

This lab reinforced the importance of DNS configuration in Active Directory environments and demonstrated real-world troubleshooting scenarios commonly encountered by system administrators and SOC analysts.
