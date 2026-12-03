# kubernetes-nextcloud

Repository to deploy [Nextcloud](https://nextcloud.com/) on Kubernetes using the official Apache image, PostgreSQL and Redis. Nextcloud provides file synchronization and sharing, calendars, contacts and applications that can be managed from its web interface.

The manifests deploy one Nextcloud pod with two containers: `nextcloud` serves the application and `nextcloud-cron` runs background jobs every five minutes. Both containers share the same persistent storage. A separate metrics exporter provides information for Prometheus.

## Requirements

Before deploying Nextcloud, prepare:

- A Kubernetes cluster with `kubectl` configured.
- A default StorageClass supporting `ReadWriteOnce`, or an existing PersistentVolume for the claim.
- A PostgreSQL instance and a dedicated database and user for Nextcloud.
- A Redis instance reachable from the Nextcloud namespace.
- An ingress controller, a DNS record pointing to it and a valid TLS certificate for the public hostname.

These manifests use the `nginx` IngressClass. Adapt the ingress annotations if your cluster uses a different controller. Select PostgreSQL and Redis versions supported by your target [Nextcloud release](https://docs.nextcloud.com/server/stable/admin_manual/installation/system_requirements.html).

## Installation

### Download the repository

Clone the repository and change to its directory:

```sh
git clone https://github.com/hfolguera/kubernetes-nextcloud.git
cd kubernetes-nextcloud
```

Run the following commands from this directory. Replace the example values with those for your environment.

### Configure the manifests

Modify `nextcloud-deployment.yaml` before applying it. The application and cron containers repeat the environment configuration; update both.

| Setting | Configuration |
| --- | --- |
| Nextcloud image | Replace `nextcloud:latest` in both containers with the same explicit version, using the Apache variant: `nextcloud:<VERSION>-apache`. |
| PostgreSQL | Set `POSTGRES_HOST` and `POSTGRES_DB` to your database endpoint and name. |
| Redis | Set `REDIS_HOST` and `REDIS_HOST_PORT` to your Redis endpoint and port. |
| Trusted domains | Replace `NEXTCLOUD_TRUSTED_DOMAINS` with your public hostname and the internal Service hostname, separated by spaces. |
| Public URL | Set `OVERWRITECLIURL` to your public HTTPS URL. Keep `OVERWRITEPROTOCOL=https` when TLS terminates at the ingress. |
| Trusted proxies | Replace `TRUSTED_PROXIES` with your ingress proxy addresses or CIDR. The included `172.16.0.0/16` is an example private pod subnet. |
| Metrics endpoint | Update the exporter’s `NEXTCLOUD_SERVER` to the internal Nextcloud Service URL on port `8080`. |

For example, the internal Service URL for the default Kubernetes cluster domain is `http://nextcloud.nextcloud.svc.cluster.local:8080`. The manifests currently use a custom cluster domain; replace all environment-specific hostnames, including any probe examples you enable.

`TRUSTED_PROXIES` accepts a space-separated list of IP addresses or CIDRs. Trusting a whole pod subnet allows every pod in that subnet to supply forwarding headers to Nextcloud. Use the subnet only when all those workloads are trusted. `APACHE_DISABLE_REWRITE_IP=1` lets Nextcloud handle the forwarded client IP itself.

If Redis requires authentication, create a Secret containing its password and reference it through `REDIS_HOST_PASSWORD` in both containers. The official image uses the individual `POSTGRES_*` and `REDIS_*` settings; the extra `DATABASE_URL` and `REDIS_URL` entries are not needed for its database or cache configuration. See the [official image configuration](https://github.com/nextcloud/docker#auto-configuration-via-environment-variables).

Modify `nextcloud-pvc.yaml` to select the storage capacity and, if required, `storageClassName`. The default claim requests `20Gi`. Keep one application replica with the included `ReadWriteOnce` storage and `Recreate` deployment strategy.

Modify `nextcloud-configmap.yaml` to adapt:

- `maintenance_window_start`: UTC start hour for eligible daily background jobs. The default `1` gives a four-hour window starting at 01:00 UTC.
- `default_phone_region`: country code for phone numbers without an international prefix. The default is `ES`.
- `serverid`: stable server identifier. The default `0` is for this single application server.
- `apc.shm_size`: APCu shared memory allocation. The default is `128M`; size it according to your workload and available memory.

### Create initial resources

Create the namespace and credentials. Use the same database username and password when creating the PostgreSQL user:

```sh
kubectl apply -f nextcloud-namespace.yaml

kubectl -n nextcloud create secret generic nextcloud-postgres-secret \
  --from-literal=username='nextcloud' \
  --from-literal=password='REPLACE_WITH_DATABASE_PASSWORD'

kubectl -n nextcloud create secret generic nextcloud-secret \
  --from-literal=nextcloud-username='admin' \
  --from-literal=nextcloud-password='REPLACE_WITH_ADMIN_PASSWORD'
```

The administrator credentials initialize a new installation. Changing the Secret later does not reset an existing Nextcloud account password. Keep credentials outside version control.

### Prepare PostgreSQL

Deploy PostgreSQL separately, for example using the [kubernetes-postgres repository](https://github.com/hfolguera/kubernetes-postgres).

From a machine with PostgreSQL client tools and access to the database, create a dedicated user and database as a PostgreSQL administrator:

```sh
createuser --host=POSTGRES_HOST --username=postgres --pwprompt nextcloud
createdb --host=POSTGRES_HOST --username=postgres --owner=nextcloud nextcloud
```

Replace `POSTGRES_HOST` and the administrator username as needed. Enter the database password used in `nextcloud-postgres-secret` when prompted for the new role password. Nextcloud creates its tables during installation.

### Deploy Nextcloud

Apply the storage, configuration, Services and Deployments:

```sh
kubectl apply -f nextcloud-pvc.yaml
kubectl apply -f nextcloud-configmap.yaml
kubectl apply -f nextcloud-service.yaml
kubectl apply -f nextcloud-deployment.yaml

kubectl -n nextcloud rollout status deployment/nextcloud --timeout=600s
kubectl -n nextcloud get pods,pvc,services
```

The first startup initializes the persistent directories and installs Nextcloud. Follow its progress with:

```sh
kubectl -n nextcloud logs deployment/nextcloud -c nextcloud --follow
```

### Configure HTTPS access

Create a TLS Secret in the `nextcloud` namespace using the certificate and private key for your public hostname:

```sh
kubectl -n nextcloud create secret tls nextcloud-tls \
  --cert=/path/to/fullchain.pem \
  --key=/path/to/privkey.pem
```

Alternatively, provision and renew the Secret through your certificate manager.

Create a file named `nextcloud-ingress.yaml` with the following content, replacing `cloud.example.com` with the hostname configured in the Deployment:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: nextcloud
  namespace: nextcloud
  annotations:
    nginx.ingress.kubernetes.io/proxy-body-size: "0"
    nginx.ingress.kubernetes.io/force-ssl-redirect: "true"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - cloud.example.com
      secretName: nextcloud-tls
  rules:
    - host: cloud.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: nextcloud
                port:
                  number: 8080
```

Apply the ingress:

```sh
kubectl apply -f nextcloud-ingress.yaml
```

If your ingress-nginx controller already has a valid default certificate for this hostname, omit `secretName` and use that certificate instead. In this homelab, the ingress is maintained separately in the [kubernetes-ingress repository](https://github.com/hfolguera/kubernetes-ingress).

The ConfigMap adds `Strict-Transport-Security: max-age=15552000` to Nextcloud's Apache responses. It does not configure HSTS for other applications or for responses generated directly by the ingress controller.

### Configure background jobs

Select Cron mode after installation:

```sh
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ background:cron'
```

The `nextcloud-cron` sidecar runs the image's existing schedule every five minutes, even when nobody visits the site. Jobs include cleanup, notifications and application tasks. Use one scheduler for this installation; disable any existing external cron job that runs the same tasks.

### Complete the configuration

Open your public HTTPS URL and sign in with the administrator account. In Administration settings:

- Review Overview for installation warnings.
- Configure SMTP in Basic settings and send a test email.
- Configure two-factor authentication and recovery codes before enforcing it for users or groups.
- Register an AppAPI deploy daemon if you need External Apps, or disable AppAPI if you do not use them.

Verify HTTPS and the application status:

```sh
curl -sSI https://cloud.example.com
curl -sSI http://cloud.example.com

kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ status'
```

HTTP should redirect to HTTPS. HTTPS should include the HSTS header and should not redirect to an HTTP login URL.

## OpenID SSO Integration
To enable integration with Authentik execute the following steps:
- As nextcloud admin, install the OpenID Connect user backend app
- In settings, add a new provider under OpenID Connect
    - Add the ClientID and Secret for Authentik application
    - Add the discovery endpoint for your Authentik's instance
    - Scope: emai profile openid
    - User ID mapping: preferred_username
    - Display name mapping: name
    - Email mapping: email
    - Disable Use unique user ID

## Upgrade

Review the target release requirements and app compatibility, and take a database and storage backup before upgrading. Update to the latest patch of the current major version before moving to the next major version. Do not skip major versions. See the [Nextcloud upgrade guide](https://docs.nextcloud.com/server/stable/admin_manual/maintenance/upgrade.html).

Check the installed version:

```sh
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ status'
```

Follow the Backup section below before continuing. Then change **both** the application and cron images in `nextcloud-deployment.yaml` to the same target version. Use an explicit version tag; with `IfNotPresent`, restarting a cached `latest` image does not reliably fetch an update.

Enable maintenance mode before replacing the running application, then apply the Deployment and follow the startup logs:

```sh
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ maintenance:mode --on'

kubectl apply -f nextcloud-deployment.yaml
kubectl -n nextcloud logs deployment/nextcloud -c nextcloud --follow
```

The official image's entrypoint updates the persisted installation and runs the required database upgrade. Use the image upgrade process rather than the web updater. See [updating the official image](https://github.com/nextcloud/docker#update-to-a-newer-version).

After initialization completes, check the rollout and application status:

```sh
kubectl -n nextcloud rollout status deployment/nextcloud --timeout=600s
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ status'
```

Confirm the expected version, `needsDbUpgrade: false` and `maintenance: false`, then test login and file access. If an upgrade fails, inspect the logs before disabling maintenance mode. The `Recreate` strategy causes an interruption while the new pod starts; Kubernetes readiness alone does not confirm the upgrade succeeded.

If Overview reports pending mimetype migrations, run the repair during low usage:

```sh
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ maintenance:repair --include-expensive'
```

**Note:** Returning to an older container image does not undo a database upgrade. Recovery requires the matching database and storage backup.

## Backup

Back up the PostgreSQL database and the entire `nextcloud-pvc`, including its `root`, `html`, `data`, `config`, `custom_apps`, `tmp` and `themes` subdirectories. Record both container image versions with each backup, and keep the manifests and Secrets in your secure backup system as well. A PVC snapshot alone does not back up PostgreSQL. See the [Nextcloud backup guide](https://docs.nextcloud.com/server/stable/admin_manual/maintenance/backup.html).

For a consistent backup, enable maintenance mode and stop the Deployment, including its cron sidecar:

```sh
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ maintenance:mode --on'

kubectl -n nextcloud scale deployment/nextcloud --replicas=0
kubectl -n nextcloud wait --for=delete pod \
  -l app.kubernetes.io/component=app,app.kubernetes.io/name=nextcloud --timeout=180s
```

With the application stopped, take a storage backup or snapshot using your storage platform and dump the PostgreSQL database from a machine that can reach it:

```sh
pg_dump --host=POSTGRES_HOST --username=nextcloud --format=custom \
  --file=nextcloud-db.dump nextcloud
```

Wait for both backups to complete and store them together outside the cluster. Restart Nextcloud and leave maintenance mode after a successful backup:

```sh
kubectl -n nextcloud scale deployment/nextcloud --replicas=1
kubectl -n nextcloud rollout status deployment/nextcloud --timeout=600s
kubectl -n nextcloud exec deployment/nextcloud -c nextcloud -- \
  su -s /bin/sh www-data -c 'php occ maintenance:mode --off'
```

## Restore

Stop Nextcloud before restoring. Restore the PVC contents and PostgreSQL database from the same backup, together with the corresponding configuration and Secrets. Use the Nextcloud image version recorded with that backup.

Restore a custom-format database dump into an empty database owned by the Nextcloud database user:

```sh
pg_restore --host=POSTGRES_HOST --username=nextcloud --dbname=nextcloud \
  --no-owner --exit-on-error nextcloud-db.dump
```

Start Nextcloud, check `occ status`, disable maintenance mode and test login and file access. Follow the [restore guide](https://docs.nextcloud.com/server/stable/admin_manual/maintenance/restore.html) when recovering an older backup; it explains when a new data fingerprint is needed to reconcile clients.

## Configuration changes

Apply changes to `nextcloud-configmap.yaml` and restart the Deployment to reload the mounted files:

```sh
kubectl apply -f nextcloud-configmap.yaml
kubectl -n nextcloud rollout restart deployment/nextcloud
kubectl -n nextcloud rollout status deployment/nextcloud --timeout=600s
```

The files are mounted using `subPath`, so updating the ConfigMap alone does not refresh them inside existing containers. The hash annotations are not automatically regenerated by `kubectl apply`.

## Monitoring and troubleshooting

The `nextcloud-metrics` Deployment exposes metrics through a ClusterIP Service on port `9100`, forwarding to the exporter's port `9205`. Configure Prometheus to scrape Service port `9100`; if discovering Service annotations, align `prometheus.io/port` with that Service port. Keep this endpoint internal unless you add authentication and access controls.

Use the following commands to inspect the application and scheduler:

```sh
kubectl -n nextcloud get pods,pvc,ingress
kubectl -n nextcloud logs deployment/nextcloud -c nextcloud --tail=100
kubectl -n nextcloud logs deployment/nextcloud -c nextcloud-cron --tail=100
kubectl -n nextcloud logs deployment/nextcloud-metrics --tail=100
kubectl -n nextcloud describe deployment nextcloud
```

Application errors are available in Administration settings -> Logging. If a PVC remains Pending, check the StorageClass, available capacity and PVC events. If HTTPS URLs or client addresses are incorrect, review the ingress forwarding headers, trusted proxy CIDR and `OVERWRITE*` settings.
