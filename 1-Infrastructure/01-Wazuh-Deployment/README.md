
# Wazuh SIEM Deployment

## 1. Lab Overview

This lab documents the deployment and configuration of a Wazuh SIEM platform in a virtualized home lab environment.

The purpose is to establish a centralized security monitoring platform for collecting, analyzing, and monitoring security events from different endpoints.

## 2. Objectives

- Deploy Wazuh SIEM platform.
- Understand Wazuh architecture and its main components.
- Verify the status of Wazuh services.
- Prepare the environment for endpoint integration.
- Establish a foundation for security monitoring and detection engineering.

## 3. Lab Environment

| Component | Details |
|---|---|
| Virtualization | VMware Workstation |
| Host OS | Windows 11 |
| SIEM Server | Ubuntu Server |
| Wazuh Version | 4.14.7 |
| Wazuh Manager | 4.14.7 |
| Wazuh Indexer | 4.14.7 |
| Wazuh Dashboard | 4.14.7 |

## 4. Wazuh Architecture

The Wazuh platform consists of three main components:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard

These components work together to collect, analyze, store, and visualize security events.


## 5. Installation Process

Wazuh was deployed using the official Wazuh Installation Assistant with the All-in-One deployment method.

The installation was performed on an Ubuntu Server virtual machine.

### Step 1: Download the Installation Assistant

```bash
curl -sO https://packages.wazuh.com/4.14/wazuh-install.sh
```

### Step 2: Run the Installation Assistant

```bash
sudo bash ./wazuh-install.sh -a
```

The `-a` option performs an All-in-One installation, deploying and configuring the following components on a single server:

- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard


## 6. Service Verification

Document the commands and results used to verify that Wazuh services are running correctly.

## 7. Network Configuration

Document the relevant network configuration and communication requirements.

## 8. Troubleshooting

Document deployment issues, their causes, and the solutions applied.

## 9. Evidence

Screenshots and technical evidence are stored in the `screenshots` directory.

## 10. Conclusion

The Wazuh SIEM platform was deployed as the central security monitoring environment for this home lab.
