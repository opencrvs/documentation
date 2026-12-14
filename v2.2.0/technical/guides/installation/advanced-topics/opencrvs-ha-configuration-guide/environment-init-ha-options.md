# Create the GitHub environment for HA

Create the environment with the regular guide [Create a GitHub environment](../../deploy-set-up-a-server-hosted-environment/create-a-github-environment/README.md). Use the answers in the next section for the questions that are different in the HA setup. Answer all other questions as the regular guide describes.

## Answers for the environment script

| Question                                  | Answer   | Reason                                                                                                                                                                                                                 |
| ----------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Do you want to enable disk encryption?    | No       | The HA setup does not use the encrypted file at `/data`. You encrypt the volume `/data-volumes` by hand. See [Disk encryption](kubernetes-server-ha-configuration.md#disk-encryption).                                |
| Do you want to configure backup?          | No       | The `Backup` workflow works only with the data stores of the `dependencies` chart. The HA setup uses a backup server that you configure by hand.                                                                       |
| Do you want to configure restore?         | No       | The `Restore` workflow works only with the data stores of the `dependencies` chart.                                                                                                                                    |
| Enable monitoring?                        | Optional | If you enable it, set the Elasticsearch host in the next section.                                                                          |

## Change the environment files

The script creates the files in the `infrastructure` repository of your country. Change them as described below, and then commit the changes.

### Add the backup server to the inventory

Open the file `environments/<environment name>/inventory.yml`. Add the `backup` section after the worker nodes:

```yaml
all:
  children:
    # ...
    backup:
      hosts:
        backup0:
          ansible_host: <backup server IP address>
```

The provision script then runs the common tasks (users, updates, tools and `fail2ban`) on the backup server too.

{% hint style="warning" %}
**\[CHECK]** The `backup` group also starts the backup tasks of the provision script. These tasks install pgBackRest and create the user `backup` on the server. The HA setup does not use them. Run the provision script for a backup server with this inventory, and make sure that it does not fail when the answer to "Do you want to configure backup?" is "No".
{% endhint %}

## Provision the servers

1. Commit the changes and push them to GitHub.
2. Run the provision script. See [Provisioning servers](../../deploy-set-up-a-server-hosted-environment/provisioning-servers/README.md).
3. Go back to [Configuration steps](README.md#configuration-steps) and continue with the next step.
