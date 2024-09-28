This plugin backups data to a generic WebDAV server. This page contains instructions on how to setup/configure a WebDAV server with [Hetzner](https://www.hetzner.com/).

# Hetzner

To create a StorageBox go to [Hetzner Robot](https://robot.hetzner.com/). Go to _Bestellung_ and click on _Storage Boxes BX_. Select a StorageBox based on your storage needs. On the next screen select a location that is close do your deployment and click on _In den Einkaufswagen_ and then _Zur Kasse_. To complete the order click on _Zahlungspflichtig bestellen_. After a short time you should get an e mail with an order confirmation. After a few minutes the StorageBox should appear under Storage Box on the Hetzner Robot website.

Click on the StorageBox and make sure that WebDAV is enabled.

![image](https://github.com/user-attachments/assets/94ad2139-0028-4ba2-8d8a-48a0c08caba9)

You can also set a new password here by clicking on _Neues Passwort erstellen_. This will create a new password for the StorageBox and show it once.

The WebDAV URL is the server with `https://` prepended. I. e. if the Server-value on the Hetzner Robot website is `u123456.your-storagebox.de` then the WebDAV-URL is `https://u123456.your-storagebox.de`.

Velero also requires a password that kopia uses to encrypt backups. (Velero uses kopia to save backups on the WebDAV server.) This password is encoded in base64. E. g. if the actual password is `static-passw0rd`, set the variable to its base64 presentation, in this case `c3RhdGljLXBhc3N3MHJkCg==`.