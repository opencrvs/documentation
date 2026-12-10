# Kubernetes server configuration

This page describes the server configuration that the HA setup needs. **Configure the volumes (disk 2, `/data-volumes`) on all Kubernetes worker nodes.**

## Hardware

Each node needs these resources. Only the worker nodes need disk 2.

| Resource                | Size                                                                                                                                                  |
| ----------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------- |
| CPU                     | 8 cores                                                                                                                                               |
| RAM                     | 16 GB                                                                                                                                                 |
| Disk 1: `/`             | 100 GB, for the operating system and the software                                                                                                     |
| Disk 2: `/data-volumes` | A separate encrypted volume for the data stores. See the size calculation below. LVM is the preferred volume manager, but this guide does not cover it. |

### Size of the data volume

Calculate the size of `/data-volumes` with the algorithm in [Production / staging / backup disk space requirements](../../deploy-set-up-a-server-hosted-environment/preparation-steps/setup-infrastructure.md#production-staging-backup-disk-space-requirements). Disk 1 holds the 100 GB for the operating system and the container images. For disk 2, use:

```
data_volumes = citizen_data + encryption_headroom
```

If monitoring and logging data stay on this server, add their space too. Use the same size on each worker node.

## Software

* Ubuntu 26.04 (current). Ubuntu 24.04 is deprecated.
* The OpenCRVS Ansible scripts install all other required software.

## Disk encryption

Use the disk encryption of your service provider if it is available. If it is not available, encrypt the `/data-volumes` volume with LUKS as described in the next section.

The OpenCRVS Ansible scripts can create an encrypted file and mount it at `/data` (see [Disk encryption](../disk-encryption.md)). The HA configuration uses the local path provisioner, a Kubernetes plugin for local volumes. This plugin creates the volumes in `/data-volumes`. Therefore, mount the encrypted disk of this section at `/data-volumes`, not at `/data`.

### Encrypt the data disk by hand

{% hint style="danger" %}
Step 2 deletes all data on the disk. Run `lsblk` to find the correct device. The examples use `/dev/sdb`.
{% endhint %}

1.  Install `cryptsetup` if it is missing:

    ```bash
    sudo apt install cryptsetup
    ```
2.  Create the LUKS container. The command asks you to type `YES` and to enter a passphrase two times.

    ```bash
    sudo cryptsetup luksFormat /dev/sdb
    ```
3.  Open the container, create the file system and mount it:

    ```bash
    sudo cryptsetup open /dev/sdb data_crypt
    sudo mkfs.ext4 -L data /dev/mapper/data_crypt
    sudo mkdir -p /data-volumes
    sudo mount /dev/mapper/data_crypt /data-volumes
    ```
4.  Unlock the disk automatically at boot. A server without a console cannot ask for a passphrase. Add a keyfile as a second key, and keep the passphrase as a fallback.

    ```bash
    sudo mkdir -m 700 /etc/luks-keys
    sudo dd if=/dev/urandom of=/etc/luks-keys/data.key bs=64 count=1
    sudo chmod 400 /etc/luks-keys/data.key
    sudo cryptsetup luksAddKey /dev/sdb /etc/luks-keys/data.key
    sudo blkid /dev/sdb
    ```

    The output of `blkid` shows the UUID of the disk and `TYPE="crypto_LUKS"`. Add this line to `/etc/crypttab`. Replace `<luks-uuid>` with the UUID.

    ```
    data_crypt UUID=<luks-uuid> /etc/luks-keys/data.key luks,nofail
    ```

    Add this line to `/etc/fstab`:

    ```
    /dev/mapper/data_crypt /data-volumes ext4 defaults,nofail 0 2
    ```
5.  Back up the LUKS header after you add the keyfile, so that the backup has both key slots. Keep the file in a safe place that is not on this server.

    ```bash
    sudo cryptsetup luksHeaderBackup /dev/sdb --header-backup-file ~/sdb-luks-header.img
    ```
6.  Test the configuration:

    ```bash
    sudo umount /data-volumes
    sudo cryptsetup close data_crypt
    sudo systemctl daemon-reload
    sudo systemctl start systemd-cryptsetup@data_crypt.service
    sudo mount -a
    df -h /data-volumes
    ```

    Then restart the server and run `df -h /data-volumes` again. The restart is the final test.

{% hint style="warning" %}
The keyfile is on the root disk. It protects the data when someone detaches, copies (snapshots) or steals the data volume alone. It does not protect the data when someone gets the whole server. In that case, do not use a keyfile and unlock the volume by hand after each boot. You can also use network-bound unlocking (Clevis and Tang) or a TPM.
{% endhint %}
