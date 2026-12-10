### Redis (Valkey)

Valkey is compatible with the Redis commands that OpenCRVS uses (`SET`, `SETEX`, `GET`, `GETDEL`, `DEL`). The chart runs these pods:

* 3 Valkey pods: 1 master and 2 replicas.
* 3 Sentinel pods. They promote a replica when the master fails.
* 2 HAProxy pods. They send each connection to the current master.

#### Add the Helm repository

```bash
helm repo add valkey https://valkey.io/valkey-helm/
helm repo update
```

#### Set common environment variables

```bash
export ENV=production
export NS_REDIS="opencrvs-redis-${ENV}"
export NS_APP="opencrvs-${ENV}"
```

#### Create the credentials

OpenCRVS services read the secret `redis-opencrvs-users` in the namespace `$NS_APP`. This secret has the user names and the passwords of the users `gateway` and `auth`, and the password of the default user. The Valkey chart needs the user names in its values file. It needs the passwords in a second secret. The keys of this second secret are the user names.

Run this script one time. It creates 3 secrets and 1 values file:

```bash
rand() { openssl rand -hex "$1"; }

# 1. Create the user names and the passwords.
DEFAULT_PASSWORD=$(rand 16)
GATEWAY_USER=gw$(rand 6); GATEWAY_PASSWORD=$(rand 16)
AUTH_USER=au$(rand 6);    AUTH_PASSWORD=$(rand 16)
SENTINEL_PASSWORD=$(rand 16)

# 2. The secret that OpenCRVS reads.
kubectl create namespace "$NS_APP" || true
kubectl create secret generic redis-opencrvs-users -n "$NS_APP" \
  --from-literal=DEFAULT_REDIS_PASSWORD="$DEFAULT_PASSWORD" \
  --from-literal=GATEWAY_REDIS_USERNAME="$GATEWAY_USER" \
  --from-literal=GATEWAY_REDIS_PASSWORD="$GATEWAY_PASSWORD" \
  --from-literal=AUTH_REDIS_USERNAME="$AUTH_USER" \
  --from-literal=AUTH_REDIS_PASSWORD="$AUTH_PASSWORD"

# 3. The secret that the Valkey chart reads. The key is the user name.
kubectl create namespace "$NS_REDIS" || true
kubectl create secret generic valkey-users -n "$NS_REDIS" \
  --from-literal=default="$DEFAULT_PASSWORD" \
  --from-literal="$GATEWAY_USER"="$GATEWAY_PASSWORD" \
  --from-literal="$AUTH_USER"="$AUTH_PASSWORD"

# 4. The password of Sentinel. The chart refuses to render without it.
kubectl create secret generic valkey-sentinel -n "$NS_REDIS" --from-literal=sentinel="$SENTINEL_PASSWORD"

# 5. The user names are not secret. They go in a values file.
cat > valkey-acl.values.yaml <<EOF
auth:
  enabled: true
  usersExistingSecret: valkey-users
  aclUsers:
    default:
      permissions: "~* &* +@all"     # the chart needs it for replication and for the health check of HAProxy
    ${GATEWAY_USER}:
      permissions: "~* +@all"
    ${AUTH_USER}:
      permissions: "~* +@all"
EOF
unset DEFAULT_PASSWORD GATEWAY_PASSWORD AUTH_PASSWORD SENTINEL_PASSWORD
```

The namespaces can exist already. Then the `kubectl create namespace` commands print an error that you can ignore.

Keep the file `valkey-acl.values.yaml`. Each `helm upgrade` of Valkey needs it. Do not run the script a second time. The `kubectl create secret` commands fail because the secrets exist, and the script writes new user names in `valkey-acl.values.yaml`. These names do not match the secrets.

#### Create the values file

Save this file as `valkey.values.yaml`:

```yaml
fullnameOverride: valkey

replica:
  enabled: true
  replicas: 3              # the master counts: 1 master and 2 replicas

sentinel:
  enabled: true
  replicas: 3
  existingSecret: valkey-sentinel

haproxy:
  enabled: true
  replicas: 2              # [CHECK] 3 pods are safer: the service keeps sending requests to a HAProxy pod on a dead node for about 50 s

# The data is on volumes, so it survives a restart of all pods.
persistence:
  enabled: true
  size: 1Gi
  storageClass: data-local

# Run only on worker nodes: the master node has no /data-volumes disk.
# Sentinel and HAProxy pods have no volume, so they do not need this rule.
affinity:
  nodeAffinity:
    requiredDuringSchedulingIgnoredDuringExecution:
      nodeSelectorTerms:
        - matchExpressions:
            - key: node-role.kubernetes.io/control-plane
              operator: DoesNotExist

# One Valkey pod on each node.
topologySpreadConstraints:
  - maxSkew: 1
    topologyKey: kubernetes.io/hostname
    whenUnsatisfiable: DoNotSchedule
    labelSelector:
      matchLabels:
        app.kubernetes.io/name: valkey
        app.kubernetes.io/instance: valkey
```

#### Install

```bash
helm upgrade --install valkey valkey/valkey --version 1.0.0 \
  --namespace "$NS_REDIS" -f valkey.values.yaml -f valkey-acl.values.yaml \
  --wait --timeout 8m
```

#### Verify

```bash
kubectl get pods -n "$NS_REDIS" -l app.kubernetes.io/instance=valkey -o wide

PASSWORD=$(kubectl get secret redis-opencrvs-users -n "$NS_APP" -o jsonpath='{.data.DEFAULT_REDIS_PASSWORD}' | base64 -d)
kubectl exec -n "$NS_REDIS" valkey-0 -c valkey -- \
  valkey-cli --no-auth-warning -h valkey-haproxy --user default --pass "$PASSWORD" INFO replication
```

* The namespace has 3 Valkey pods, 3 Sentinel pods and 2 HAProxy pods.
* The 3 Valkey pods run on 3 different worker nodes. No Valkey pod runs on the master node.
* The command shows `role:master` and `connected_slaves:2`.

#### Point OpenCRVS and Dependencies to Redis

Open the file `environments/<environment name>/opencrvs-services/values.override.yaml`. Add these lines:

```yaml
redis:
  host: valkey-haproxy.opencrvs-redis-<environment name>.svc.cluster.local
```

Open the file `environments/<environment name>/dependencies/values.override.yaml`. Add these lines:

```yaml
redis:
  enabled: false
```

Replace `<environment name>` with the name of the environment. Then commit the change.

* The value `redis.host` must be the HAProxy service. HAProxy always sends the connection to the current master. The services `valkey` and `valkey-read` also send requests to replicas, and replicas refuse writes.
* The OpenCRVS clients connect to one host name. They do not support Redis Sentinel.
* The secret `redis-opencrvs-users` must exist in `$NS_APP` before you run the workflow **Deploy OpenCRVS**. The `opencrvs-services` chart does not create it. The default name of the secret (`redis.users_secret`) does not change.
* `redis.enabled: false` stops the `dependencies` chart from deploying its own Redis. It also stops the chart from creating a secret `redis-opencrvs-users` in `$NS_DEPS`. The workflow **Deploy OpenCRVS** copies this secret from `$NS_DEPS` to `$NS_APP` if it exists, and the copy replaces your secret.
