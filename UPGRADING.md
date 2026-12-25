# Upgrading and going back

**Upgrade:** bump `chart_version` and `terraform apply` (Terraform path), or bump the
Application's `targetRevision` (ArgoCD path). Read the flavor's upgrade notes first.

An upgrade runs database migrations when the new API starts, and the database then works with the
new version. The backup you take before the upgrade, together with the version you run now, is
your way back. The commands use release and namespace `marshal`.

## Before every upgrade

Write down the chart version (`helm list -n marshal`) and the installer tag you applied
(`git describe --tags`). On ArgoCD, the version is `targetRevision` in your Application.

Back up Postgres right before the upgrade. The first query prints the database version, a number
such as `266|f`: keep it with the backup. Back up the app secret too (`marshal-app-secrets`, or
the one named in `secrets.existingSecret`): without `KMS_LOCAL_KEY`, stored credentials cannot be
decrypted.

**Managed database** (RDS, Cloud SQL, any Postgres outside the chart). The client pod reaches a
database on a private address. Use a client image at least as new as your database server. A
provider snapshot makes a good second copy.

```bash
DB_URL="$(kubectl get secret marshal-db -n marshal -o jsonpath='{.data.database-url}' | base64 -d)"
kubectl run marshal-db-client -n marshal --image=postgres:16-alpine --restart=Never -- sleep 86400
kubectl wait --for=condition=Ready pod/marshal-db-client -n marshal

kubectl exec -n marshal marshal-db-client -- \
  psql "$DB_URL" -Atc "SELECT version, dirty FROM schema_migrations;"
kubectl exec -n marshal marshal-db-client -- \
  pg_dump "$DB_URL" --format=custom > marshal-before-upgrade.dump &&
kubectl exec -i -n marshal marshal-db-client -- pg_restore -f /dev/null < marshal-before-upgrade.dump &&
echo "backup complete"

kubectl delete pod marshal-db-client -n marshal
```

**Single-node k3s datastores** (`provision_datastores = true`):

```bash
kubectl exec -n marshal deploy/marshal-postgres -- \
  psql -U marshal -d marshal -Atc "SELECT version, dirty FROM schema_migrations;"
kubectl exec -n marshal deploy/marshal-postgres -- \
  pg_dump -U marshal -d marshal --format=custom > marshal-before-upgrade.dump &&
kubectl exec -i -n marshal deploy/marshal-postgres -- pg_restore -f /dev/null < marshal-before-upgrade.dump &&
echo "backup complete"
```

**Bundled chart Postgres** (`database_mode = "bundled"`):

```bash
kubectl exec -n marshal marshal-postgresql-0 -- sh -c \
  'PGPASSWORD="$POSTGRES_PASSWORD" psql -U marshal -d marshal -Atc "SELECT version, dirty FROM schema_migrations;"'
kubectl exec -n marshal marshal-postgresql-0 -- sh -c \
  'PGPASSWORD="$POSTGRES_PASSWORD" pg_dump -U marshal -d marshal --format=custom' > marshal-before-upgrade.dump &&
kubectl exec -i -n marshal marshal-postgresql-0 -- pg_restore -f /dev/null < marshal-before-upgrade.dump &&
echo "backup complete"
```

Go on when the output says `backup complete`, which means the whole file was read back. Keep the
file: before you try an upgrade again, rename it, so a new backup does not replace it.

## After the upgrade

Either move forward to a later release, which keeps all your data, or go back to the version you
ran before by restoring the backup together with the previous chart version. **Going back loses
the work recorded after the backup:** Spaces created since, run history, audit events, settings
changes, and new users and API keys.

Read the database version and compare it with the number you kept. A higher number means the
release changed the database: go back with the steps below. The same number means it did not: set
the previous chart version and apply, or sync.

**Managed database:**

```bash
DB_URL="$(kubectl get secret marshal-db -n marshal -o jsonpath='{.data.database-url}' | base64 -d)"
kubectl run marshal-db-client -n marshal --image=postgres:16-alpine --restart=Never -- sleep 86400
kubectl wait --for=condition=Ready pod/marshal-db-client -n marshal
kubectl exec -n marshal marshal-db-client -- \
  psql "$DB_URL" -Atc "SELECT version, dirty FROM schema_migrations;"
kubectl delete pod marshal-db-client -n marshal
```

**Single-node k3s datastores:**

```bash
kubectl exec -n marshal deploy/marshal-postgres -- \
  psql -U marshal -d marshal -Atc "SELECT version, dirty FROM schema_migrations;"
```

**Bundled chart Postgres:**

```bash
kubectl exec -n marshal marshal-postgresql-0 -- sh -c \
  'PGPASSWORD="$POSTGRES_PASSWORD" psql -U marshal -d marshal -Atc "SELECT version, dirty FROM schema_migrations;"'
```

`helm rollback` and `argocd app rollback` change the services and leave the database as it is, and
the previous API does not start on a newer database. If you ran one, apply or sync the newer
version again, then follow these steps.

### 1. Save work from newer Spaces

Spaces created after the backup are not in it, and Marshal removes them after the restore. Push
their code and download the files you want to keep first.

### 2. Stop Marshal

On ArgoCD with automated sync, turn it off first (`argocd app set marshal --sync-policy none`). If
another app manages this Application, turn off automated sync on that app before this one, so it
stays off. Then:

```bash
kubectl scale deploy/marshal-api deploy/marshal-gateway -n marshal --replicas=0
kubectl wait --for=delete pod -n marshal -l app.kubernetes.io/component=api --timeout=120s
```

### 3. Restore the database

These commands replace the Marshal database with the contents of your backup.

**Managed database.** The user in the connection string needs to own the database and be allowed
to create databases.

```bash
DB_URL="$(kubectl get secret marshal-db -n marshal -o jsonpath='{.data.database-url}' | base64 -d)"
ADMIN_URL="$(printf '%s' "$DB_URL" | sed -E 's#/[^/?]+(\?.*)?$#/postgres\1#')"
kubectl run marshal-db-client -n marshal --image=postgres:16-alpine --restart=Never -- sleep 86400
kubectl wait --for=condition=Ready pod/marshal-db-client -n marshal
DB_NAME="$(kubectl exec -n marshal marshal-db-client -- psql "$DB_URL" -Atc "SELECT current_database();")"

kubectl exec -i -n marshal marshal-db-client -- pg_restore -f /dev/null < marshal-before-upgrade.dump &&
kubectl exec -n marshal marshal-db-client -- psql "$ADMIN_URL" -v ON_ERROR_STOP=1 \
  -c "DROP DATABASE \"$DB_NAME\" WITH (FORCE);" \
  -c "CREATE DATABASE \"$DB_NAME\";" &&
kubectl exec -i -n marshal marshal-db-client -- \
  pg_restore --dbname="$DB_URL" --no-owner --exit-on-error < marshal-before-upgrade.dump &&
echo "restore complete"

kubectl delete pod marshal-db-client -n marshal
```

**Single-node k3s datastores:**

```bash
kubectl exec -i -n marshal deploy/marshal-postgres -- pg_restore -f /dev/null < marshal-before-upgrade.dump &&
kubectl exec -n marshal deploy/marshal-postgres -- psql -U marshal -d postgres -v ON_ERROR_STOP=1 \
  -c "DROP DATABASE marshal WITH (FORCE);" \
  -c "CREATE DATABASE marshal OWNER marshal;" &&
kubectl exec -i -n marshal deploy/marshal-postgres -- \
  pg_restore -U marshal -d marshal --exit-on-error < marshal-before-upgrade.dump &&
echo "restore complete"
```

**Bundled chart Postgres:**

```bash
kubectl exec -i -n marshal marshal-postgresql-0 -- pg_restore -f /dev/null < marshal-before-upgrade.dump &&
kubectl exec -n marshal marshal-postgresql-0 -- sh -c \
  'PGPASSWORD="$POSTGRES_PASSWORD" psql -U marshal -d postgres -v ON_ERROR_STOP=1 -c "DROP DATABASE marshal WITH (FORCE);" -c "CREATE DATABASE marshal;"' &&
kubectl exec -i -n marshal marshal-postgresql-0 -- sh -c \
  'PGPASSWORD="$POSTGRES_PASSWORD" pg_restore -U marshal -d marshal --exit-on-error' < marshal-before-upgrade.dump &&
echo "restore complete"
```

**Go on only when the commands print `restore complete`.** Otherwise leave Marshal stopped, fix the
cause and run the commands again. A Marshal that starts on an empty or partial database treats
the Spaces it does not find as gone, and removes their disks.

### 4. Install the previous version

**Terraform:** go back to the installer tag you applied before, set `chart_version` in
`terraform.tfvars` (or `TF_VAR_chart_version`) back to the previous version, then:

```bash
git checkout <previous installer tag>
terraform init -upgrade
terraform plan
terraform apply
```

Read the plan before you apply, and stop if it replaces a node group or node pool, a database or
a network.

**ArgoCD:** revert the commit that changed `targetRevision`, apply the Application, then sync.
If another app manages the Application, sync that app in place of the `kubectl apply`.

```bash
git revert <commit>
git push
kubectl apply -f application.yaml
argocd app sync marshal
```

`argocd app get marshal` shows the previous version as the target before you go on.

### 5. Start Marshal

After `terraform apply` the services stay stopped until you scale them up, and an ArgoCD sync may
start them itself. The commands are right in both cases. Use the replica count you run, which is 2
by default:

```bash
kubectl scale deploy/marshal-api deploy/marshal-gateway -n marshal --replicas=2
kubectl rollout status deployment/marshal-api -n marshal
```

Turn automated sync back on if you turned it off. Then check the version, sign in and open a
Space.

## What a restore changes

The database returns to the moment of the backup. Your object store is left as it is.

- **Spaces from before the backup** keep their newest saved files, including changes made after
  the backup. A restore does not roll files back.
- **Spaces created after the backup** are removed from the cluster automatically. Their saved
  files, and any other storage first created after the backup, are cleaned up later.
- **Spaces deleted after the backup** return to the list. Do not count on their files.
- **People and access** return to the backup too. Members you removed afterwards are members
  again, and keys you revoked afterwards work again, so review members and API keys. Passwords
  changed afterwards return to the earlier ones.
- **Sign-ins** made after the backup sign in again.
