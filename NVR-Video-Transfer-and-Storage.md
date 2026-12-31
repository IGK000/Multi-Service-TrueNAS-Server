# NVR Video Transfer and Storage

NVR Video Transfer and Storage – NVR to TrueNAS via FTPS

A dedicated dataset and account were configured on TrueNAS to receive surveillance footage directly from the NVR. Rather than relying on manual file transfers, the goal was to establish automated transfers between the NVR and the NAS.

## FTP and FTPS Support

The NVR supported both standard FTP and FTPS (FTP over TLS), allowing recorded footage and scheduled recordings to be transferred to a network storage server.

FTPS was selected instead of standard FTP to provide an encrypted connection between the NVR and TrueNAS.

Standard FTP transmits credentials and data without encryption, whereas FTPS uses TLS to protect the connection.

The NVR supported Explicit FTPS, which operates over the standard FTP port (21) and negotiates TLS during connection establishment.

## TrueNAS FTP Server Configuration

FTP service was configured and enabled on TrueNAS to accept connections from the NVR.

The configuration involved:

1. Creating a dedicated dataset for camera recordings.
2. Creating a dedicated TrueNAS user account for the NVR.
3. Assigning the account appropriate read/write permissions to the camera dataset.
4. Enabling the FTP service on TrueNAS.
5. Configuring TLS support for encrypted FTPS connections.
6. Enabling and configuring the FTPS service on the NVR.
   
To enable encrypted FTPS communication, the truenas_default certificate was selected which is a TrueNAS self signed certficate.

You can also generate a different self signed certificate using OpenSSL.
Example certificate generation:

```bash
mkdir -p /root/ftps
cd /root/ftps

openssl req -x509 -nodes -days 825 \
-newkey rsa:2048 \
-keyout ftps.key \
-out ftps.crt \
-subj "/CN=TRUENAS-IP" \
-addext "subjectAltName=IP:TRUENAS-IP" \
-addext "extendedKeyUsage=serverAuth"

#This certificate is generated with RSA-2048 encryption, an 825-day validity period, and the NAS IP address included in its subject alternative name.
```
Import the generated certificate and private key into TrueNAS through:

Credentials → Certificates → Import

The imported certificate can then be selected for the FTP service's TLS configuration.

A self-signed certificate provides encryption but is not automatically trusted by clients. Its certificate identity and trust must be handled appropriately.

## Configuring the NVR

Once the TrueNAS FTP service was configured, the NVR was configured to send recordings to the NAS.

The connection settings included:
```text
Setting

Configuration

Server Address:TrueNAS IP address
Port: 21
Protocol: Explicit FTPS
Username: TrueNAS FTP account I made just for the NVR
Password: The accounts password
Remote Directory: Camera backup dataset directory/the accounts home directory
Transmission Mode: Auto
```

The NVR was configured to use the dedicated account rather than an administrative TrueNAS account.

## Establishing the FTPS Connection

After configuring both systems, the NVR was pointed to the TrueNAS server using its local network address.

 - The connection was established using Explicit FTPS, allowing the NVR to negotiate TLS with the TrueNAS FTP service before transferring files.

The transfer configuration was tested to verify that:

 - The NVR could authenticate to TrueNAS.

 - The configured remote directory was accessible.

 - The account had permission to write recordings.

 - TLS negotiation completed successfully.

 - Recorded footage was transferred into the intended dataset.



## Lessons Learned

 - The NVR used Explicit FTPS rather than Implicit FTPS.

 - A TLS certificate must be configured on the FTP server before encrypted transfers can work.

 - Self-signed certificates require appropriate client trust handling.

 - FTP authentication and dataset filesystem permissions are separate requirements.

 - A successful connection does not necessarily mean the NVR can write files.

 - Proper account permissions must be configured to enable write access.



## Final Result

The NVR and TrueNAS server were successfully configured to communicate using FTPS.

Recorded NVR footage could be transferred automatically from the NVR to the dedicated TrueNAS storage dataset without requiring manual file copying.

This provided centralized surveillance storage while adding TLS encryption to protect FTP credentials and transferred data during network communication.
