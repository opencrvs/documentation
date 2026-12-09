# Prepare the cluster

All commands in this page run on your workstation or Kubernetes master node.

## Storage

The data stores store their data on volumes (PVCs). The volumes must be in `/data-volumes` on each worker node, and must stay on the node. See [Kubernetes server configuration](kubernetes-server-ha-configuration.md).

{% hint style="info" %}
The `dependencies` chart of OpenCRVS can store data in a host path (`storage_type: host_path`). The vendor charts of this guide use PVCs, don't be confused with non-HA implementation.
{% endhint %}

1.  Check that the data disk is mounted on each worker node:

    ```bash
    findmnt /data-volumes
    ```

    The command shows the disk that is mounted at `/data-volumes`. If it shows nothing, mount the disk (see [Disk encryption](kubernetes-server-ha-configuration.md#disk-encryption)) before you continue. When `/data-volumes` is not a mount point, the provisioner creates it as a folder on the root disk.
2.  Install the Rancher local path provisioner. **\[CHECK]** The PoC used the provisioner of minikube (v0.0.22) with its default path. The `pathPattern` option needs a newer version. The steps for v0.0.37 come from its manifest, its README and its source code. They were not run in a cluster.

    ```bash
    kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.37/deploy/local-path-storage.yaml
    ```
3.  Change the base path of the provisioner. The config map `local-path-config` has the key `config.json`. The key `nodePathMap` in this file lists the base path of each node. The default path is `/opt/local-path-provisioner`, which is on the root disk.

    Get the names of the worker nodes:

    ```bash
    kubectl get nodes
    ```

    Open the config map:

    ```bash
    kubectl -n local-path-storage edit configmap local-path-config
    ```

    Replace the value of the key `config.json`. Add one entry for each worker node. Do not add the entry `DEFAULT_PATH_FOR_NON_LISTED_NODES`. Then the provisioner cannot create volumes on a node that is not in the list, for example the master node.

    ```yaml
    data:
      config.json: |-
        {
          "nodePathMap": [
            { "node": "<worker node 1>", "paths": ["/data-volumes"] },
            { "node": "<worker node 2>", "paths": ["/data-volumes"] },
            { "node": "<worker node 3>", "paths": ["/data-volumes"] }
          ]
        }
    ```

    Do not change the other keys (`setup`, `teardown` and `helperPod.yaml`). When you add a worker node later, add it to this list.

    Restart the provisioner and wait until the rollout finishes:

    ```bash
    kubectl -n local-path-storage rollout restart deployment local-path-provisioner
    kubectl -n local-path-storage rollout status deployment local-path-provisioner
    ```

    The provisioner also reloads the config map by itself after a delay. If `config.json` is not valid, the automatic reload fails and the provisioner continues with the old path. After a restart, an error in `config.json` is easy to see: the new pod does not start, and `rollout status` does not finish. Read the logs to see the error:

    ```bash
    kubectl -n local-path-storage logs -l app=local-path-provisioner --tail=20
    ```
4.  Create a storage class that keeps the data when you delete a PVC and uses a readable folder name (`/data-volumes/<namespace>/<pvc name>`). The path in `nodePath` must be one of the paths in `nodePathMap`.

    ```yaml
    apiVersion: storage.k8s.io/v1
    kind: StorageClass
    metadata:
      name: data-local
    provisioner: rancher.io/local-path
    volumeBindingMode: WaitForFirstConsumer
    reclaimPolicy: Retain
    parameters:
      nodePath: /data-volumes
      pathPattern: "{{ .PVC.Namespace }}/{{ .PVC.Name }}/"
    ```

{% hint style="info" %}
The values files in this chapter use `storageClass: data-local`. After the first data store starts, check the path of its volumes. Each path must start with `/data-volumes/`:

    ```bash
    kubectl get pv -o custom-columns=NAME:.metadata.name,PATH:.spec.hostPath.path
    ```
{% endhint %}

{% hint style="warning" %}
The storage class keeps the data (`reclaimPolicy: Retain`), and the folder name has no random part. A new PVC with the same name in the same namespace uses the old folder with the old data. The provisioner does not clean the folder. This protects the data after an accidental delete of a PVC. But it also means that the old data stays after a test installation. For example, an Elasticsearch node can start with the cluster state of the old cluster, and it cannot join the new cluster.

Before you install a data store again from the start, delete its volumes and its folders. Run the second command on each worker node:

```bash
kubectl get pv | grep "<namespace of the data store>"      # delete the released volumes with kubectl delete pv
sudo rm -rf /data-volumes/<namespace of the data store>
```
{% endhint %}

