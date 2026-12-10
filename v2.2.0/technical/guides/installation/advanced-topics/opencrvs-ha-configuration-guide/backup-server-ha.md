## Backup setup

### What gets backed up

| Data                                    | Method                                                                 | Destination on the backup server              | Retention                                            |
| --------------------------------------- | ---------------------------------------------------------------------- | --------------------------------------------- | ---------------------------------------------------- |
| Postgres (all OpenCRVS databases)       | CloudNativePG with the Barman Cloud plugin: base backups and a continuous WAL archive | S3 bucket `postgres`                          | 30 days (chart value)                                |
| Documents (RustFS, bucket `ocrvs`)      | Copy job (`rclone`) to the backup server                               | S3 bucket `documents`                         | **\[TODO]** Decide                                   |
| Elasticsearch                           | Optional: snapshots to S3. The default recovery is the [Reindexing](../opencrvs-maintenance-tasks/reindexing.md) job. | S3 bucket `elasticsearch`                     | **\[TODO]** Decide                                   |
| Redis (Valkey)                          | No backup | -                                             | -                                                    |

Notes:

* The backups of the `dependencies` chart (SSH, `rsync`, encrypted archives) do not back up the HA data stores. Leave `backup.enabled` at its value in the `dependencies` chart and do not use the workflows **Backup** and **Restore** for the HA data stores.
* The Barman Cloud plugin and the Elasticsearch snapshots need an S3 endpoint.

### Prepare the backup server

Prerequisites:
- The backup server runs Ubuntu 24.04 or newer, and you have `sudo` access.
- It has a disk that is encrypted (see [Disk encryption](../disk-encryption.md)).
- The firewall is on (see [Ubuntu Firewall configuration](../ubuntu-firewall-configuration.md)).

In this guide, you set up the RustFS binary as a systemd service (RustFS mode "single node, single disk"). These steps follow the [RustFS documentation for Linux](https://docs.rustfs.com/en/installation/linux).

{% hint style="warning" %}
This mode has no redundancy. If the disk of the backup server fails, the backups are lost. Decide how to protect them: a second copy on another server, or a redundant disk volume under the operating system.
{% endhint %}

1.  **Prepare the disk.** The RustFS documentation recommends a dedicated disk with an XFS file system, mounted at `/data/rustfs0` (label the disk, and add it to `/etc/fstab` with the options `defaults,noatime,nodiratime`). Add the steps for your disk. Then create the folders:

    ```bash
    sudo mkdir -p /data/rustfs0 /var/log/rustfs
    ```
2.  Create a user for the service, without a login shell:

    ```bash
    sudo groupadd -r rustfs-user
    sudo useradd -M -r -g rustfs-user -s /usr/sbin/nologin rustfs-user
    sudo chown rustfs-user:rustfs-user /data/rustfs0 /var/log/rustfs
    sudo chmod 750 /data/rustfs0 /var/log/rustfs
    ```
3.  Install the binary. Use the same version as the RustFS chart in the cluster (1.0.6). The command checks the SHA256 sum of the file. For a server with an ARM processor, use `aarch64` instead of `x86_64`.

    ```bash
    sudo apt-get install -y unzip curl
    RUSTFS_VERSION=1.0.6
    cd "$(mktemp -d)"
    curl -fLO "https://github.com/rustfs/rustfs/releases/download/${RUSTFS_VERSION}/rustfs-linux-x86_64-musl-v${RUSTFS_VERSION}.zip"
    curl -fLO "https://github.com/rustfs/rustfs/releases/download/${RUSTFS_VERSION}/SHA256SUMS"
    sha256sum --check --ignore-missing SHA256SUMS
    unzip "rustfs-linux-x86_64-musl-v${RUSTFS_VERSION}.zip"
    sudo install -m 0755 rustfs /usr/local/bin/rustfs
    ```

    **Air-gapped servers:** download the 2 files on another computer and copy them.
4.  Create the keys of the backup server. Save them in your password manager. All backups use these keys.

    ```bash
    BACKUP_ACCESS_KEY=$(openssl rand -hex 12)
    BACKUP_SECRET_KEY=$(openssl rand -hex 24)
    echo "$BACKUP_ACCESS_KEY $BACKUP_SECRET_KEY"
    ```
5.  Create the environment file:

    ```bash
    sudo tee /etc/default/rustfs >/dev/null <<EOF
    RUSTFS_ACCESS_KEY=${BACKUP_ACCESS_KEY}
    RUSTFS_SECRET_KEY=${BACKUP_SECRET_KEY}
    RUSTFS_VOLUMES="/data/rustfs0"
    RUSTFS_ADDRESS=":9000"
    RUSTFS_CONSOLE_ENABLE=false
    RUSTFS_REGION="us-east-1"
    RUSTFS_OBS_LOGGER_LEVEL=error
    RUSTFS_OBS_LOG_DIRECTORY="/var/log/rustfs/"
    EOF
    sudo chmod 600 /etc/default/rustfs
    ```

    The value `RUSTFS_REGION` is the region that the Barman Cloud plugin, the snapshots and the copy job use (`us-east-1`). To use the web console, set `RUSTFS_CONSOLE_ENABLE=true` and `RUSTFS_CONSOLE_ADDRESS=":9001"`, and allow port 9001 only from your workstation.
6.  Create the systemd unit:

    ```bash
    sudo tee /etc/systemd/system/rustfs.service >/dev/null <<'EOF'
    [Unit]
    Description=RustFS Object Storage Server
    Documentation=https://rustfs.com/docs/
    After=network-online.target
    Wants=network-online.target

    [Service]
    Type=notify
    NotifyAccess=main
    User=rustfs-user
    Group=rustfs-user
    WorkingDirectory=/usr/local
    EnvironmentFile=-/etc/default/rustfs
    ExecStart=/usr/local/bin/rustfs $RUSTFS_VOLUMES
    LimitNOFILE=1048576
    LimitNPROC=32768
    TasksMax=infinity
    Restart=always
    RestartSec=10s
    OOMScoreAdjust=-1000
    SendSIGKILL=no
    TimeoutStartSec=120s
    TimeoutStopSec=30s
    NoNewPrivileges=true
    ProtectHome=true
    PrivateTmp=true
    PrivateDevices=true
    ProtectClock=true
    ProtectKernelTunables=true
    ProtectKernelModules=true
    ProtectControlGroups=true
    RestrictSUIDSGID=true
    RestrictRealtime=true
    StandardOutput=append:/var/log/rustfs/rustfs.log
    StandardError=append:/var/log/rustfs/rustfs-err.log

    [Install]
    WantedBy=multi-user.target
    EOF
    sudo systemctl daemon-reload
    sudo systemctl enable --now rustfs
    systemctl status rustfs
    curl -i http://localhost:9000/health
    ```
7.  Allow TCP port 9000 only from the 3 Kubernetes nodes:

    ```bash
    for NODE_IP in <node 1 IP> <node 2 IP> <node 3 IP>; do
      sudo ufw allow from "$NODE_IP" to any port 9000 proto tcp
    done
    ```
8.  **TLS.** The commands in this list use plain HTTP. Use HTTPS in production. The steps are in the section [RustFS configuration with TLS](#rustfs-configuration-with-tls) at the end of this page, and in the [RustFS documentation](https://docs.rustfs.com/en/integration/tls-configured). With TLS, change `http://localhost:9000` in the commands of steps 6 and 9 to `https://<backup host name>:9000`.
9.  Create the buckets with `rc`, the command-line client of RustFS. Run the commands on the backup server. Then port 9000 stays closed to your workstation.

    Install `rc`. The commands check the SHA256 sum of the file. For a server with an ARM processor, use `ARCH=arm64`.

    ```bash
    RC_VERSION=0.1.38
    ARCH=amd64
    cd "$(mktemp -d)"
    curl -fLO "https://github.com/rustfs/cli/releases/download/v${RC_VERSION}/rustfs-cli-linux-${ARCH}-v${RC_VERSION}.tar.gz"
    curl -fLO "https://github.com/rustfs/cli/releases/download/v${RC_VERSION}/rustfs-cli-linux-${ARCH}-v${RC_VERSION}.tar.gz.sha256"
    sha256sum --check "rustfs-cli-linux-${ARCH}-v${RC_VERSION}.tar.gz.sha256"
    tar -xzf "rustfs-cli-linux-${ARCH}-v${RC_VERSION}.tar.gz" rc
    sudo install -m 0755 rc /usr/local/bin/rc
    ```

    Add the alias `backup` and create the buckets. The shell variables from step 4 must be set. If they are not set, run `rc alias set backup http://localhost:9000`. Then enter the keys when `rc` asks for them.

    ```bash
    # With TLS, use the URL https://<backup host name>:9000 and add the option
    # --ca-bundle <path of the file rustfs_cert.pem>
    rc alias set backup http://localhost:9000 "$BACKUP_ACCESS_KEY" "$BACKUP_SECRET_KEY"

    for BUCKET in postgres documents elasticsearch; do
      rc bucket create --ignore-existing "backup/${BUCKET}"
    done
    rc bucket list backup/
    ```

    The last command shows the 3 buckets. Example output:

    ```text
    ✓ Bucket 'backup/postgres' created successfully.
    ✓ Bucket 'backup/documents' created successfully.
    ✓ Bucket 'backup/elasticsearch' created successfully.
    [2026-12-02 19:10:14]         0B documents/
    [2026-12-02 19:08:41]         0B elasticsearch/
    [2026-12-02 19:08:41]         0B postgres/
    ```

    The alias saves the keys as plain text in the file `~/.config/rc/config.toml`. Remove the alias when you finish:

    ```bash
    rc alias remove backup
    ```

### Additional information

#### RustFS configuration with TLS

This section makes a self-signed certificate for the backup server. Run the commands on the backup server.

```bash
# Create the folder for the TLS files
sudo mkdir -p /etc/rustfs/tls
BACKUP_HOSTNAME=<host name>     # for example backup.example.com
BACKUP_IP=<IP address>          # for example 192.0.2.10

# Create the certificate and the key. The certificate has the host name and the IP address.
sudo openssl req -x509 -newkey rsa:2048 -sha256 -days 365 -nodes \
  -keyout /etc/rustfs/tls/rustfs_key.pem -out /etc/rustfs/tls/rustfs_cert.pem \
  -subj "/CN=$BACKUP_HOSTNAME" \
  -addext "subjectAltName=DNS:$BACKUP_HOSTNAME,IP:$BACKUP_IP" \
  -addext "basicConstraints=critical,CA:FALSE" \
  -addext "keyUsage=critical,digitalSignature,keyEncipherment" \
  -addext "extendedKeyUsage=serverAuth"

# Set the owner. The user and the group can be different: check your setup.
sudo chown -R rustfs-user:rustfs-user /etc/rustfs

# Tell RustFS where the certificate is, and restart the service
echo RUSTFS_TLS_PATH="/etc/rustfs/tls" | sudo tee -a /etc/default/rustfs >/dev/null
sudo systemctl restart rustfs
```

Check the HTTPS connection. The option `--resolve` sends the request to this server, also if the host name has no DNS record:

```bash
curl -i --cacert /etc/rustfs/tls/rustfs_cert.pem --resolve "${BACKUP_HOSTNAME}:9000:127.0.0.1" "https://${BACKUP_HOSTNAME}:9000/health"
```

{% hint style="warning" %}
**Certificate lifetime.** The certificate above is valid for 365 days (`-days 365`). When it expires, the clients do not trust the backup server any more, and all backups fail: the copy job of the documents, the Barman Cloud plugin of Postgres, the snapshots of Elasticsearch, and `rc`. Write the date of expiry in your calendar, and renew the certificate before this date. To see the date, run:

```bash
sudo openssl x509 -in /etc/rustfs/tls/rustfs_cert.pem -noout -enddate
```

The certificate is self-signed, so each client trusts this exact file. After a renewal, restart RustFS. Then give the new file to every client:

* The config map `backup-server-ca` in `$NS_S3` (the documents). See [Use HTTPS to the backup server](rustfs-ha.md#use-https-to-the-backup-server).
* The secret `backup-server-ca` in `$NS_PG` (Postgres). See [Use HTTPS to the backup server](cloudnative-pg.md#use-https-to-the-backup-server).
* The secret `es-backup-truststore` in `$NS_ES` (the snapshots of Elasticsearch). See [Use HTTPS to the backup server](opencrvs-ha-deployment-guide.md#use-https-to-the-backup-server).
* The file of the option `--ca-bundle` of `rc`.
{% endhint %}

{% hint style="warning" %}
RustFS has one root identity in this setup. All backups use the same keys. **\[TODO]** Create dedicated users, and configure a separate key and secret for each backup bucket.
{% endhint %}