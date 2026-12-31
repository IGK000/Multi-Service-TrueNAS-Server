# Multi-Service-TrueNAS-Server
A multifunctional home server built using TrueNAS SCALE, designed to centralize network storage and file sharing, provide secure FTPS camera video long term backup, and host network services using Docker.

## Project Overview

This project documents the setup and configuration of a multipurpose TrueNAS server designed to provide centralized network storage, file sharing, network-wide DNS filtering, and backup storage for surveillance camera footage.

The goal was to build a centralized home server capable of supporting multiple services while maintaining organized storage, controlled user access, and reliable communication between Windows and Linux systems.

## Project Goals

- Centralized network-attached storage (NAS).
- SMB file sharing between Windows and Linux.
- User and group-based access control.
- Centralized storage for NVR camera recordings and backups.
- Pi-hole DNS filtering for network-wide ad and tracker blocking.
- Separate storage datasets for different services and users.
- Reliable access to shared files across the local network.

## Hardware & Software

| Component | Purpose |
|----------------|-------------------------------|
| TrueNAS        | NAS operating system          |
| Storage drives | Centralized storage           |
| Windows PC     | SMB client                    |
| Linux PC       | SMB client                    |
| Docker         | Hosting Pi-Hole               |
| Pi-hole        | DNS filtering                 |
| NVR            | Surveillance recording source |
| SMB/CIFS       | Network file sharing          |
| FTPS           | NVR video transfer            |

## Storage Architecture

Storage is organized using separate datasets to keep different services and workloads isolated.

Example dataset structure:

```text
Storage Pool
│
├── Docker Storage
├── Docker Stacks
├── Camera_Backups
├── Shared
│   ├── Windows
│   ├── Linux
│   └── General
└── Transfers
```

Dataset separation helps simplify permissions, storage management, and future expansion.

## User and Group Management

One of the most important parts of the setup was configuring user accounts and permissions correctly.

### Creating User Accounts

1. Navigate to Credentials → Local Users.
2. Create a dedicated account for each user or service that requires access.
3. Assign a unique username and password.
4. Configure the user's primary group.

### Creating Groups

Navigate to Credentials → Local Groups.

Example group structure:

| Group | Purpose |
|---|---|
| NAS_Admins | Administrative access |
| NAS_Users | General file access |
| Camera_Users | Camera backup access |
| File_Transfer | Shared transfer directory |

### Group-Based Permissions

Instead of assigning permissions individually to every user, groups can be assigned access to specific datasets.

Recommended approach:

- Use separate groups for different access requirements.
- Assign groups to datasets using ACL permissions.
- Grant only the permissions required.
- Verify permissions from an actual client account.
- Avoid granting unrestricted access to the entire storage pool.

**Important:** TrueNAS ACLs and Unix permissions must be configured consistently. Changing ownership or permissions from the Linux command line can conflict with ACL settings managed through TrueNAS.



## Documentation


The following guides explain the individual components and explain how to reproduce the results.

| Guide                                                               | Description                                                                        |
| --------------------------------------------------------------------| -----------------------------------------------------------------------------------|
| [SMB File Sharing](SMB-File-Sharing.md)                             | How I setup file sharing between Windows and Linux using TrueNAS.                  |
| [NVR Video Transfer and Storage](NVR-Video-Transfer-and-Storage.md) | Getting the NVR to securely transfer video footage to my TrueNAS Server using FTPS.|
| [Docker Pi-Hole Setup](Docker-Pi-Hole-Setup.md)                     | Deploying and configuring Pi-Hole in Docker on a TrueNAS machine.                  |

---


## Security Considerations

- Use unique credentials for each account.
- Restrict administrative access.
- Apply least-privilege permissions.
- Keep TrueNAS and installed applications updated.
- Monitor storage health and available capacity.
- Maintain backups of important data.

## Future Improvements

- Automated backups and snapshots.
- Remote access through a secure VPN.
- Improved monitoring and alerting.
- Storage health notifications.
- Centralized monitoring through the existing Wazuh SIEM environment without update conflicts.

## Skills Demonstrated

- NAS deployment and administration.
- ZFS storage management.
- SMB/CIFS configuration.
- Linux system administration.
- Windows/Linux interoperability.
- User and group administration.
- ACL and filesystem permissions.
- DNS filtering and network services.
- Troubleshooting network storage.
- Service isolation and security practices.

## Conclusion

This project demonstrates the deployment of a multipurpose home server using TrueNAS to centralize storage, run docker containers, and securely backup NVR video footage in near real time.

The project combined storage administration, secure file transfer, network configuration, access control, and Linux/Windows interoperability into a single infrastructure environment.

## Contributing

If you're interested in building a similar environment, improving the documentation, or experimenting with additional TrueNAS capabilities, contributions and suggestions are welcome.

Feel free to open an issue or submit a pull request.
