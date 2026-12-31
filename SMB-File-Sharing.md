# SMB File Sharing

SMB was configured on my TrueNAS server to allow Windows and Linux systems to access centralized storage allowing me to transfer screenshots and any other files across them without having to use E-mail or USB drives.

## Creating an SMB Share in TrueNAS

Assuming you already have your storage pools setup these are the steps to configure SMB shares in TrueNAS.

1. Navigate to Shares → Windows (SMB) Shares.
2. Create a new SMB share.
3. Select the appropriate dataset.
4. Configure an account for share access and permissions.
5. Enable the SMB service.
6. Connect from Windows or Linux.
7. Type in your username and password.

### Windows Connection

Open File Explorer and press enter then fill in the account credentials you made in TrueNAS:

```text
\\TRUENAS-IP\Shared
```

Alternatively, map the share as a network drive.

### Linux Connection

Install SMB client utilities:

```bash
sudo apt install cifs-utils smbclient
```

Check available shares:

```bash
smbclient -L //TRUENAS-IP -U username
#Promts you to enter the password
#Use the SMB share name you made earlier with the SMB service enabled for the next couple commands where I put NAME_OF_THE_SHARE
```

Create a mount directory:

```bash
sudo mkdir -p /mnt/truenas
```

Mount the share:

```bash
sudo mount -t cifs //TRUENAS-IP/NAME_OF_THE_SHARE /mnt/truenas -o username=USERNAME,uid=$(id -u),gid=$(id -g),vers=3.0
```

# Persistent mounting
For persistent mounting, configure `/etc/fstab` using a protected credentials file rather than storing passwords directly in the mount command.

First you'll need to create the file in the /root folder and change it's permissions:
```bash
sudo nano /root/.smbcredentials
#Since this file is being created in the /root directory root will be the owner

#Put this inside the .smbcredentials file and save
username=YOUR_TRUENAS_SMB_ACCOUNT
password=YOUR_TRUENAS_SMB_ACCOUNT_PASSWORD

#Run this command to change the files permissions
sudo chmod 600 /root/.smbcredentials
```
Now you can modify your `/etc/fstab` file for persistent mounting of the SMB share on your trueNAS. 
```bash
nano /etc/fstab
```
Add this script to the /etc/fsatb file:
```bash
//YOUR_NAS_IP/NAME_OF_THE_SHARE /mnt/truenas cifs credentials=/root/.smbcredentials,uid=1000,gid=1000,iocharset=utf8,vers=3.0,_netdev,nofail,noauto,x-systemd.automount 0 0
```
Test your setup:
```bash
sudo systemctl daemon-reload
sudo mount -a
ls -la /mnt/truenas
```
If it didn't mount you might need to check that you used the correct name for the share or any typos.

Now every time you start your Linux machine you should have persistent mounting of your TrueNAS SMB share.

The network share can even be visible in the UI of your Files program on Linux just sign into the UI with the TrueNAS account made earlier and you can drag and drop to share between Windows and Linux.


# Troubleshooting SMB / Lessons Learned

### 1. SMB Permission Issues

A user may successfully authenticate to an SMB share but still be unable to view or modify files.

**Lesson:** SMB authentication and filesystem permissions are separate layers. Verify both the share configuration and the dataset ACL.

### 2. Linux Mounting Issues

Incorrect mount paths or malformed `/etc/fstab` entries can cause mounting failures.

Useful commands:

```bash
sudo mount -a
findmnt
df -h
smbclient -L //TRUENAS-IP -U username
```

**Lesson:** Test manual mounting before adding persistent mount configurations.

### 3. User Account Visibility

A user may see the share but not the files stored inside it.

**Lesson:** Verify dataset ownership, ACL inheritance, group membership, and effective permissions. Being able to access a share does not automatically grant access to its contents.

### 4. Storage Organization

Placing every service and user into one large shared directory can make permissions difficult to maintain.

**Lesson:** Separate datasets by purpose and apply permissions at the appropriate level.

# Final Result

I have an SMB service setup and administered on my TrueNAS that is able to be shared by different computers on my network enabling seamless file transfer and storage between them for improved workflow efficiency.
