# Clevis and Tang for the data disk (assessment)

This page assesses network-bound unlocking of the encrypted data disk with Clevis and Tang. It answers three questions: how hard it is to build, what it protects, and what it costs to run.

{% hint style="info" %}
This is an assessment. It is not a validated procedure for production. The mechanism was tested in a lab (see [Lab results](#lab-results)). The boot sequence on real servers was not tested. Test it on your PoC servers before you rely on it.
{% endhint %}

## Summary

| Question | Answer |
| --- | --- |
| Is it technically hard? | No. Clevis and Tang are packages in Ubuntu 24.04 and 26.04 (component `universe`). They work with the LUKS2 volumes that OpenCRVS already creates, without a new format. |
| Where is the effort? | In the operation, not in the code: where Tang runs, what happens when Tang is down, and what you do with the old key copies. |
| HA guide servers (disk `/dev/sdb`, `crypttab`) | Low. About 1 to 2 days to write and test the steps on a PoC. The steps are in [Track A](#track-a-ha-guide-servers). |
| `infrastructure` repository (file `/cryptfs_file_sparse.img` at `/data`) | Medium. About 8 to 10 working days for one engineer who knows the repository. This includes migration of existing servers, tests and documentation. See [Track B](#track-b-the-infrastructure-repository). |
| Tang with high availability (2 of 3 servers) | About 2 to 3 more days. |
| Main risk | Tang becomes a dependency of every reboot. If Tang is down, the nodes do not unlock by themselves. |

## How Clevis and Tang work

* **Clevis** runs on the node. It adds one more key slot to the LUKS header. The key of this slot is not stored. At boot, Clevis calculates it again with the help of a Tang server.
* **Tang** is a small HTTP service. It holds a signing key and an exchange key. It is stateless. It never sees the LUKS key and it keeps no list of clients.
* The disk header holds the data that Clevis needs, and the Tang server holds the secret half. A copy of the disk alone cannot be unlocked. It can be unlocked at a place that can reach the Tang server.
* The node checks the Tang server by the thumbprint of its key. You set the thumbprint when you bind the disk. The protocol is made for plain HTTP, so TLS is optional.
* The old passphrase stays in its key slot. It is the recovery path.

```mermaid
flowchart LR
  A["Node boots"] --> B["Network is up"]
  B --> C["Clevis reads the header of the LUKS volume"]
  C -->|"HTTP request, node IP address"| D["Tang server<br/>(for example the backup server)"]
  D -->|"Answer without the key"| C
  C --> E["Volume is opened and mounted"]
  E --> F["containerd and kubelet start"]
```

## What it protects

| Situation | Today (keyfile or key from the backup server) | Clevis and Tang |
| --- | --- | --- |
| Someone copies the disk or a snapshot and takes it away | The copy can hold what is needed to unlock it | The copy cannot be unlocked outside the allowed network |
| Someone starts a copy of the whole server inside the same network | Unlocked | **Unlocked.** Tang does not authenticate clients. The network position is the only check. |
| Someone has root on a running node | The volume is open anyway | The volume is open anyway |
| The Tang server is lost or off | Not applicable | The nodes do not unlock at boot. Use the passphrase or a second Tang server. |
| A LUKS header backup is stolen | It holds the key slots | It also holds the Clevis data. It unlocks wherever Tang is reachable. Keep it off the network. |
| A copy of the disk made **before** the change | Stays as it was | **Stays as it was.** The old key material still opens it. Only a new volume key helps (`cryptsetup reencrypt`). |

{% hint style="warning" %}
Tang is not an authentication service. The firewall of the Tang server is the control. Allow only the IP addresses of the cluster nodes.
{% endhint %}

## Design decisions

### Where Tang runs

| Option | Assessment |
| --- | --- |
| On the backup server | The simplest option. The backup server already exists and the nodes already depend on it to unlock. It does not add a new failure point. Tang and the backups share one server. |
| On 1 separate small server | Better separation. One more server to run and to protect. |
| On 3 separate servers, 2 of 3 needed | Survives the loss of 1 server. An attacker needs 2 servers. Adds 2 servers and about 2 to 3 days. |
| In the Kubernetes cluster | **Not possible.** The cluster cannot start until the disk is unlocked. |
| TPM 2.0 together with Tang | Binds the disk to the hardware and to the network. Needs a TPM or a virtual TPM. Many hosting providers do not offer it. |

If there is no backup server (single-server mode), there is no natural place for Tang. Use a small Tang server that your country runs, or keep the local key and accept the limits of that mode.

### The key escrow

The LUKS passphrase must stay available for recovery. Do not keep a copy that a secret from the cluster can open. Today the key on the backup server is encrypted with the backup passphrase. That passphrase is also a Kubernetes secret, and the workflows sync it into the cluster. After the change:

* Do not store the LUKS key on the backup server with the backup passphrase.
* Keep the LUKS passphrase in a place that the nodes and the cluster cannot read: the GitHub environment secret and an offline copy.
* Remove from the nodes the files that only the old boot script used: `/root/backup-encryption-passphrase.txt` and `/root/.ssh/backup_host_private_key`.

### Tang and key rotation

Rotation works and was tested (see [Lab results](#lab-results)):

1. Hide the old keys on the Tang server (rename the files with a leading dot). Create new keys.
2. Bind again every client: `clevis luks regen`.
3. Delete the old keys only after all clients moved.

If you delete the old keys first, the clients cannot unlock. The passphrase recovers them.

## Track A: HA guide servers

This track is for the workers in this guide. The data disk is the block device `/dev/sdb`, opened with `crypttab`. See [Kubernetes server configuration](./kubernetes-server-ha-configuration.md#disk-encryption). It replaces the keyfile on the root disk.

Use `clevis-systemd` for this track. Its unit `clevis-luks-askpass.path` answers the password request of systemd for the entries of `crypttab` that have the option `_netdev`.

**On the Tang host** (for example the backup server):

```bash
sudo apt install tang
sudo /usr/libexec/tangd-keygen /var/lib/tang
sudo systemctl enable --now tangd.socket
```

Tang listens on TCP port 80. The socket unit sets the owner of the key files when it starts. Allow only the nodes:

```bash
sudo ufw allow from <worker IP> to any port 80 proto tcp
```

Read the thumbprint of the Tang key (run it on a worker):

```bash
THP=$(curl -sf http://<Tang host>/adv | jose fmt -j- -g payload -y -o- | jose jwk use -i- -r -u verify -o- | jose jwk thp -i-)
echo "$THP"
```

Run the same command on the Tang host, with `http://127.0.0.1/adv`, and compare the two values before you bind. This protects the bind from a man in the middle.

**On each worker:**

```bash
sudo apt install clevis clevis-luks clevis-systemd
sudo clevis luks bind -d /dev/sdb tang '{"url":"http://<Tang host>","thp":"<thumbprint>"}'
```

The command asks for the existing passphrase. Then change the line in `/etc/crypttab`. Use `none` instead of the keyfile, and add `_netdev`:

```
data_crypt UUID=<luks-uuid> none luks,_netdev,nofail
```

In `/etc/fstab`, add `_netdev` to the options of `/data-volumes`. Then enable the unit:

```bash
sudo systemctl enable clevis-luks-askpass.path
sudo clevis luks list -d /dev/sdb
```

After the first successful unlock with Clevis, remove the keyfile slot. Find its number with `sudo cryptsetup luksDump /dev/sdb`, then:

```bash
sudo cryptsetup luksKillSlot /dev/sdb <slot of the keyfile>
sudo shred -u /etc/luks-keys/data.key
```

Keep the passphrase slot. Make a new header backup and keep it away from the network.

Not tested in the lab, and needed for production:

* **Ordering of the services.** With `nofail`, a failed unlock does not stop the boot. Then the local path provisioner can write to the root disk. Make `containerd` and `kubelet` wait for the mount with a drop-in in `/etc/systemd/system/<service>.service.d/` that has `RequiresMountsFor=/data-volumes`.
* **A real reboot.** The final test is a restart of the server. See the notes on testing below.

{% hint style="info" %}
Testing tips. systemd caches a passphrase that it already got, so a second `systemctl start systemd-cryptsetup@data_crypt.service` can succeed while Tang is off. For a real test, add the option `password-cache=no` to the line in `crypttab`, or restart the server. If you restart the unit `clevis-luks-askpass.service` many times, systemd stops it with `start-limit-hit`. Run `systemctl reset-failed` and start the path unit again.
{% endhint %}

## Track B: the `infrastructure` repository

This track is for the encrypted file `/cryptfs_file_sparse.img` that the Ansible scripts create and mount at `/data`. Boot is handled by `reboot.service` and `files/cryptfs/decrypt.sh`. The volume is LUKS2 and sits on a loop device, so `clevis-systemd` does not apply. The boot script calls `clevis luks unlock` itself.

### What changes

| Work package | Effort (days) |
| --- | --- |
| **Tang on the backup server.** Install the package, create the keys, open the port for the node IP addresses only, read the thumbprint into an Ansible fact. | 1 |
| **Clevis on the nodes.** Install the packages. Bind each volume (idempotent: skip when `clevis luks list` shows a binding). | 1.5 |
| **Boot script.** A Clevis mode in `decrypt.sh`: attach the loop device, retry, set a time limit, open, mount. Change `reboot.service`. | 1 |
| **Remove the old material.** Stop copying the SSH key and the passphrase to the nodes. Delete them on existing nodes. Change the checks and the workflow inputs. | 0.5 to 1 |
| **Key escrow.** Stop wrapping the LUKS key with the backup passphrase. Write the recovery runbook. | 1 |
| **Migration of existing servers.** Run on a copy first. A way back (`clevis luks unbind`). | 1 to 2 |
| **Tests.** Docker tests with a real LUKS volume, as in the lab, and one run on a staging server with a real reboot. | 1.5 |
| **Documentation.** [Disk encryption](../disk-encryption.md) and this guide. | 1 |
| **Total** | **8.5 to 10** |

The estimate is for one engineer who knows the repository, with a single Tang server. Add 2 to 3 days for 2 of 3 Tang servers (`sss` pin). Add about 2 days for a TPM pin where a TPM exists.

### What the code looks like

The bind needs the passphrase as a file. The volumes that `bootstrap.sh` makes have a passphrase with a trailing newline (the script uses `echo`). Clevis strips the newline when it reads from standard input, so `-k -` does not match (see [Findings](#findings-that-change-the-work)). Use a file on tmpfs with the same bytes, and delete it after the bind. Give the key to the task on standard input, not as an argument.

```bash
umask 077
cat > /run/luks-bind.key                 # key + newline, read from stdin
clevis luks bind -d "$LOOP" -k /run/luks-bind.key tang "$CFG"
shred -u /run/luks-bind.key
```

The boot script needs a time limit and a retry. This version was tested in the lab, including a Tang server that came up 25 seconds late:

```bash
LOOP=$(losetup -j "$FS_FILE" | cut -d: -f1 | head -1)
[ -n "$LOOP" ] || LOOP=$(losetup --find --show "$FS_FILE") || exit 1
for i in $(seq 1 12); do
  cryptsetup status "$DEV_MAP_NAME" >/dev/null 2>&1 && break
  timeout 20 clevis luks unlock -d "$LOOP" -n "$DEV_MAP_NAME" && break
  sleep 5
done
cryptsetup status "$DEV_MAP_NAME" >/dev/null 2>&1 || { echo "ERROR: could not unlock"; exit 1; }
mount "/dev/mapper/$DEV_MAP_NAME" "$MOUNT_PATH"
```

The drop-ins of `containerd` and `kubelet` already require `reboot.service`, so they do not start when the unlock fails. In the lab, with Tang off, the unit failed and `/data` stayed unmounted. The drop-ins themselves were not part of the lab.

## Lab results

**Environment.** Throwaway systems on one Apple Silicon laptop (arm64). Volumes on loop devices. Tang on the same host (localhost). No real network, no firewall, no hardware.

| System | Packages |
| --- | --- |
| Ubuntu 24.04.5 (privileged container) | clevis 20-1ubuntu0.24.04.1, tang 14-2ubuntu1, cryptsetup 2.7.0 |
| Ubuntu 26.04.1 (privileged container and a virtual machine with systemd) | clevis 20-1ubuntu2, tang 15-3ubuntu1, cryptsetup 2.8.4 |

The volumes were created like `files/cryptfs/bootstrap.sh` does it (LUKS2, passphrase with `echo`).

| Check | Result |
| --- | --- |
| Bind a `bootstrap.sh` volume to Tang with a key file | Works. The volume then has 2 key slots. |
| Bind with `-k -` (standard input), with or without newline | Fails on such a volume |
| Bind with `-k <(...)` (process substitution) | Fails (`Unable to save/update key slot`). Use a real file. |
| Unlock with Tang up, read the data | Works (24.04 and 26.04) |
| Unlock with the old passphrase after the bind | Works |
| Unlock when Tang is off (connection refused) | Fails at once (exit code 1) |
| Unlock when the server accepts the connection and never answers | **Hangs.** Still running after 200 s. Clevis sets no time limit. |
| A copy of the image file, attached on a "different machine" | Unlocks while Tang is reachable |
| 2 of 3 Tang servers (`sss`, threshold 2) | Unlocks with 3 and with 2 servers up. Fails with 1. |
| Rotation: hide old key, add new key | The old binding still unlocks |
| `clevis luks regen` after the rotation, then delete the old key | Works |
| Delete the Tang key without `regen` | The client cannot unlock. The passphrase recovers it. |
| 26.04 with `clevis-systemd`: `crypttab` entry with `_netdev`, `systemctl start systemd-cryptsetup@...` | `clevis-luks-askpass` answered the request. The volume was opened and mounted within 2 s. |
| 26.04: real restart of the machine, custom unit with the boot script above, Tang up | Unlocked and mounted at `/data` |
| Same, Tang started 25 s after boot | 5 failed attempts, then unlocked and mounted. Boot did not stop. |
| Same, Tang never started (3 attempts) | The unit failed after about 15 s. `/data` was not mounted. |

### Findings that change the work

1. **The passphrase of existing volumes ends with a newline.** `clevis luks bind -k -` strips it. Use a key file with the exact bytes.
2. **Clevis has no time limit.** The Tang request has no timeout. Always run it with `timeout`.
3. **A Tang server that is down fails at once, so the boot script must retry.**
4. **A copy of the disk image unlocks wherever Tang answers.** The firewall of the Tang server is the control.
5. **systemd caches the passphrase.** A repeated unlock test can pass without Tang.
6. **Ubuntu packaging.** The package `tang` starts a socket on port 80 and keeps the keys in `/var/lib/tang`. The programs are in `/usr/libexec/` (`tangd-keygen`, `tangd-rotate-keys`). Creating the keys is a manual step.

### Not tested

* A real reboot of a server with a real block device and `crypttab` (the lab loop device does not get a device unit from udev after a restart).
* Whether `clevis-luks-askpass` keeps retrying while Tang is late in the `crypttab` track. The script has a retry loop. The ask file had no time limit. This was read in the source, not run to the end.
* The ordering of `containerd` and `kubelet` in Track A.
* Tang on another host, with a firewall that allows only the nodes.
* The interactive question of `clevis luks bind`.
* x86_64 servers.

## Risks and open questions

| Topic | Question |
| --- | --- |
| Single-server mode | Where does Tang run? There is no backup server. |
| Tang and backups on one server | Is this separation enough, or does your threat model need a separate Tang server? |
| LUKS version of old servers | Check with `cryptsetup luksDump` that the volumes are LUKS2. Clevis on LUKS1 needs the extra package `luksmeta`. The lab used LUKS2 only. |
| Existing copies | Do you need `cryptsetup reencrypt` (new volume key) for volumes whose old copies may exist? It runs for hours on a large volume. |
| Reboot of the whole site | After a power loss the backup server must be up before the nodes. Define the start order. |
| Recovery | Who holds the passphrase, and who may use it? Write and test the runbook. |
| Tang keys | Who rotates them, how often, and how does the team learn that a client missed a rotation (`clevis luks report`)? |
| Hosting provider | Does the provider offer disk encryption of its own? Then this layer may not be needed (see [Disk encryption](../disk-encryption.md)). |

## References

* [Clevis](https://github.com/latchset/clevis) and [Tang](https://github.com/latchset/tang), upstream projects.
* [clevis-luks-unlockers(7)](https://manpages.ubuntu.com/manpages/noble/man7/clevis-luks-unlockers.7.html), early boot and late boot unlock.
* [Rotating Tang server keys and updating bindings on clients](https://docs.redhat.com/fr/documentation/red_hat_enterprise_linux/9/html/security_hardening/rotating-tang-keys_configuring-automated-unlocking-of-encrypted-volumes-using-policy-based-decryption), Red Hat.
* [Ubuntu packages for clevis](https://launchpad.net/ubuntu/+source/clevis).
