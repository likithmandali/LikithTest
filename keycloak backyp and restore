# Keycloak – Backup and Restore Runbook

| Document control | Detail |
| --- | --- |
| Status | Draft – implementation and restore testing pending |
| Version | 1.0 |
| Last updated | December 22, 2026 |
| Owner | Platform / SRE team (proposed) |
| Reviewers | Database, Cloud Infrastructure, IAM / Security and application owners |
| Review cadence | Quarterly and after major configuration or version changes (proposed) |
| Related change / incident | [Jira ticket] |

> **Important:** This runbook describes the proposed recovery process based on the supplied repository and implementation guide. It is not evidence of a successful restore, approved retention policy or current live configuration. Never test recovery against the active identity database or change live SSO traffic without an approved change.

## 1. Purpose and scope

Establish a repeatable backup and recovery process for the shared Keycloak identity service and its dependent console SSO and bastion SSH integrations. Recovery must preserve identity data, application configuration and security controls, and demonstrate that authorized users can authenticate after restoration.

This procedure addresses accidental data deletion, database corruption, application/namespace failure, failed upgrades and loss of the hosting cluster. A regional outage requires separately approved cross-region recovery capability. High availability (HA) is complementary; it is not a substitute for backups.

## 2. Current documented architecture

| Component | Documented implementation | Recovery dependency |
| --- | --- | --- |
| Keycloak | Red Hat Build of Keycloak Operator, one configured application replica | Compatible Operator and application versions, Keycloak custom resource |
| Database | AWS Aurora PostgreSQL, port 5432 | Cluster backup, writer endpoint, parameters, network and KMS access |
| Credentials | AWS Secrets Manager → External Secrets Operator → Kubernetes Secret | IAM trust and permissions, secret references and restored credentials |
| Console authentication | Shared Keycloak using OIDC authorization code flow | Realm, confidential client, issuer, callbacks, client secret, group mappings and cluster RBAC |
| OpenResty | NGINX + Lua; console and OAuth routing | ConfigMap, Deployment, Service, Routes, redirects, cookie rewriting and affinity |
| Token proxy | Specific Route and Lua location in OpenResty | Correct redirect URI rewrite during server-side token exchange |
| Bastion authentication | Custom C PAM module; OAuth2 device flow | Public client, group mapper, PAM binary/source, SSHD/PAM policy and HTTPS connectivity |

The shared service is documented as UAT-hosted; console integrations are designed to depend on it. Actual environment inventory and rollout status must be confirmed. The bastion guide reports inconsistent DEV phases and UAT pending. Do not assume all environments are live.

Logical recovery dependencies:

```text
Aurora snapshot / PITR ──> isolated Aurora cluster + writer
                                  |
Git + versions + secrets ──> recovery Keycloak
                                  |
                 +----------------+----------------+
                 |                                 |
          Test console SSO                 Test bastion SSH
          via OpenResty / OAuth            via custom PAM
```

## 3. Recovery objectives and backup policy

The following are proposed starting values, subject to approval, cost analysis and restore testing.

| Control | Proposed target |
| --- | --- |
| Recovery Point Objective (RPO) | 5 minutes for native PITR; confirm actual latest restorable time |
| Recovery Time Objective (RTO) | 2 hours for end-to-end identity service recovery; measure during exercises |
| Aurora automated backup retention | 35 days |
| Scheduled snapshots via AWS Backup | Daily / 30 days; weekly / 90 days; monthly / 12 months |
| Manual snapshot | Before database schema changes, Keycloak upgrades and major authentication changes |
| Backup encryption | Approved KMS key and restricted restore permissions |
| Backup copy | Evaluate separate account and region, including KMS and restore access |
| Restore exercise | Quarterly and after significant upgrades |
| Backup failure notification | Alert Platform/SRE and database owner; track remediation |

Avoid redundant continuous backup policies; choose Aurora native PITR or an approved AWS Backup continuous-backup design. Manual snapshots require an explicit expiration/cleanup process; they do not automatically expire with automated backups. Snapshot copies and longer retention incur costs.

## 4. Prerequisites and pre-flight checks

- Approved change or incident record and named recovery lead.
- AWS permissions for RDS/AWS Backup, KMS and Secrets Manager; least-privilege access to the target account and region.
- OpenShift administrative permissions for recovery namespace, Operator, Routes, and OAuth/RBAC only where authorized.
- Access to approved Git revisions, image/version inventory, custom PAM build artifact and certificate reissuance process.
- Separate recovery database, namespace, hostname, IAM permissions, secret and test clients. Restrict inbound/outbound traffic; prevent accidental production callbacks, email delivery, identity federation or provisioning.
- Confirm an independent, authorized emergency access path that does not depend on the failed Keycloak.
- Verify approved capacity and costs; record cleanup owner.

For CLI examples, replace every placeholder, choose the approved AWS profile/region and cluster context, and review identifiers before any write. Commands are examples, not tested against the live environment.

```bash
aws sts get-caller-identity
aws configure get region
oc whoami
oc config current-context
oc get keycloak -A
```

## 5. Backup procedure

### 5.1 Inspect existing Aurora backups (read-only)

AWS Console: RDS → Databases → select the Keycloak Aurora cluster → Maintenance & backups.

Record retention, earliest/latest restorable time, backup window, snapshot status, engine version, writer/reader topology, encryption, KMS key, deletion protection, parameter groups, VPC, subnet group and security groups.

```bash
aws rds describe-db-clusters \
  --db-cluster-identifier "$SOURCE_DB" \
  --query 'DBClusters[0].{Retention:BackupRetentionPeriod,Latest:LatestRestorableTime,Earliest:EarliestRestorableTime,Version:EngineVersion,Encrypted:StorageEncrypted,Protection:DeletionProtection}' \
  --output table
```

**Success:** Backup retention meets the approved policy, the recovery window is non-empty and the latest restorable time meets the RPO. Investigate discrepancies before proceeding.

### 5.2 Configure automated backups and long-term snapshots

1. Locate the source Aurora cluster and its Terraform definition; confirm ownership to avoid configuration drift.
2. Through the approved infrastructure change, configure backup retention, backup window and deletion protection. Review pending modifications and change timing.
3. In AWS Backup, create or select the approved encrypted vault; configure scheduled snapshot rules and resource selection for the intended Aurora cluster only.
4. Configure least-privilege backup/restore roles and notifications for failed or expired backup jobs.
5. Evaluate protected/cross-account copies and regional recovery if required. Review KMS grants and key lifecycle; do not enable irreversible vault controls without approval.
6. Confirm the first scheduled recovery point completes and record its ID and expiration.

### 5.3 Create a manual baseline / pre-change snapshot

AWS Console: RDS → Snapshots → Take snapshot → DB cluster. Select the approved source and use a change-linked timestamped name.

CLI alternative (creates a billable backup; use only after approval):

```bash
SNAPSHOT_ID="keycloak-baseline-$(date -u +%Y%m%d-%H%M%S)"
aws rds create-db-cluster-snapshot \
  --db-cluster-identifier "$SOURCE_DB" \
  --db-cluster-snapshot-identifier "$SNAPSHOT_ID"
aws rds wait db-cluster-snapshot-available \
  --db-cluster-snapshot-identifier "$SNAPSHOT_ID"
```

Record snapshot ID, source identifier, creation time UTC, status, encryption and change ticket. Never treat an in-progress snapshot as a completed recovery point.

### 5.4 Preserve application and integration configuration

Capture the approved Git commit, Operator/channel/CSV version, application image digest and database engine version. Inventory the running state using read-only commands:

```bash
oc get keycloak -n "$KC_NAMESPACE" -o yaml
oc get subscription,csv -n "$KC_NAMESPACE"
oc get route,svc -n "$KC_NAMESPACE"
oc get externalsecret,secretstore -n "$KC_NAMESPACE"
oc get deployment,configmap,svc,route -n "$PROXY_NAMESPACE"
oc get oauth cluster
oc get clusterrolebinding
```

Review output in a restricted workspace before saving. ConfigMaps and manifests can contain sensitive values; never commit raw secrets or complete unreviewed exports to Git or Confluence. Record the relevant namespace RoleBindings, operator scope, TLS references, external DNS and ingress, SSO issuer/claims/client settings, and managed-service identity-provider configuration. Version-specific manual realm configuration must be captured via controlled admin automation.

Confirm that the manually configured token proxy Route, console API fallback Route and console Service ClientIP affinity are either represented in approved automation or documented explicitly. Preserve the PAM source/package, build dependencies, authorized group policy and bastion SSHD/PAM configuration separately.

### 5.5 Preserve secrets, certificates and keys

Maintain an access-controlled recovery inventory of secret *references*, not secret values: database user/password, OIDC client secret, TLS private key/certificate, external federation credentials and signing-key dependencies. Preserve KMS access and certificate reissuance procedures. The database backup contains sensitive identity records and potentially signing key material; restrict restore rights and encrypt storage. Rotate any known exposed credentials.

### 5.6 Optional realm export

Realm exports supplement database backups; they are not equivalent to a database restore and do not preserve all operational state. Prefer exporting from an isolated restored database with a version-compatible Keycloak image and no concurrently running Keycloak nodes against that database.

```bash
/opt/keycloak/bin/kc.sh export --dir /secure-export --users different_files
```

Supply the isolated database configuration through approved secret injection. Encrypt and restrict generated files, verify integrity, record the retention and never store them in Git or Confluence. Do not execute the command against the active shared database without an approved consistent-export procedure.

## 6. Restore procedure

### 6.1 Choose the recovery path

| Failure | Preferred action |
| --- | --- |
| Pod failure | Allow Operator to reconcile; investigate startup errors. No database restore if DB is healthy. |
| Namespace loss | Reconstruct approved manifests, secrets and Operator scope; reconnect only after confirming the original application is stopped and DB healthy. |
| Accidental user/group/realm deletion | Restore an isolated copy from before the event; recover only affected data via supported APIs where practical. |
| Database corruption or failed schema migration | Restore compatible database and application versions; assess data changes since the recovery point. |
| Hosting cluster loss | Rebuild in approved recovery environment; reuse healthy database or restore a backup if necessary. |

Full database rollback may undo unrelated user changes and access revocations. Confirm business and security impact before switching traffic.

### 6.2 Restore Aurora to a separate cluster

1. Determine incident time in UTC and choose an available recovery point before the incident.
2. For PITR: RDS → Automated backups → Restore to point in time; select the approved time.
3. For snapshot recovery: RDS → Snapshots → select the available snapshot → Restore snapshot.
4. Choose a unique recovery identifier, compatible engine version, private network, approved DB subnet/parameter groups, encryption/KMS settings and restrictive security group.
5. Restore and ensure the writer instance is available. The CLI/API restore creates the cluster; an explicit writer instance creation is required if using those interfaces.
6. Record new writer endpoint, restore completion time, recovery point and database health. Confirm it differs from the live database and permits only the recovery environment.
7. Securely reconcile database credentials with the restored state; a snapshot taken before password rotation may require recovery-specific credentials.

CLI inspection example (read-only after restore):

```bash
aws rds describe-db-clusters \
  --db-cluster-identifier "$RECOVERY_DB" \
  --query 'DBClusters[0].{Status:Status,Writer:Endpoint,Version:EngineVersion,Members:DBClusterMembers}' \
  --output table
```

**Stop condition:** Any unexpected database identifier, public exposure, unavailable writer, incompatible engine or inaccessible KMS key.

### 6.3 Deploy isolated recovery Keycloak

Create a dedicated recovery overlay from approved manifests, rather than directly applying the live UAT overlay. Ensure the Operator watches the recovery namespace and use the same compatible Keycloak version as the backup. Omit realm imports and bootstrap tasks that could modify restored realm state. Set an isolated hostname/TLS Route and database Secret.

Illustrative custom-resource patch (adapt to installed CRD):

```yaml
spec:
  instances: 1
  db:
    vendor: postgres
    host: <recovery-writer-endpoint>
    port: 5432
    database: keycloak
    usernameSecret:
      name: keycloak-recovery-db-secret
      key: username
    passwordSecret:
      name: keycloak-recovery-db-secret
      key: password
```

Use a recovery-only ExternalSecret/SecretStore and IAM access. Do not reference the live DB secret. Block outbound mail/federation and other side effects during testing.

```bash
# Review the rendered output locally; it may contain sensitive configuration.
oc kustomize overlays/recovery
oc apply -k overlays/recovery --dry-run=server
# Only after change approval and review of all target namespaces/resources:
oc apply -k overlays/recovery
oc get keycloak,pods -n "$RECOVERY_NAMESPACE"
oc get events -n "$RECOVERY_NAMESPACE" --sort-by=.lastTimestamp
```

Verify application readiness, healthy DB connectivity and supported schema version. Review logs securely. No production hostnames, identity providers, DNS or bastions should be modified during this exercise.

### 6.4 Restore integrations for isolated validation

- **Console SSO:** Configure dedicated test client, issuer and callback URIs, approved client secret and test RBAC. Deploy test OpenResty configuration and token Route, validate Lua redirect/token request rewriting, cookie paths, affinity and console API behavior. Do not repoint existing cluster OAuth.
- **Bastion SSH:** Use an isolated test bastion and recovery-specific PAM configuration/compiled artifact. Enable the documented device-flow client and group mapper; test HTTPS certificate verification. Check effective SSHD/PAM policy and permitted groups. The documented `sufficient` PAM rule may allow password fallback; a rejected group must not result in normal-path access.
- **Certificates and public networking:** Validate DNS, Route admission, TLS chain and permitted network connectivity in the isolated recovery environment.
- **Identity state:** Reconcile disabled users, group removals, revoked credentials, keys and any security changes made after the selected backup. Do not restore outdated authorization state to service without IAM approval.

## 7. Recovery validation and acceptance

| Test | Expected result | Result / evidence |
| --- | --- | --- |
| Backup available | Verified encrypted recovery point; completion and UTC timestamps recorded | Pending |
| Database restore | Recovery cluster and writer available; source unchanged | Pending |
| Keycloak readiness | Compatible version starts and connects to recovery-only DB | Pending |
| Realm, users and groups | Expected samples/counts, disabled accounts and membership verified | Pending |
| Clients and flows | Approved client settings, MFA policy, signing keys and token issuance validated | Pending |
| Console SSO | Login/logout, callback, token exchange, cookies and authorized API access succeed | Pending |
| Console negative test | Unauthorized test user cannot access restricted resources | Pending |
| Bastion device flow | Device code, browser approval, polling and UserInfo group check succeed | Pending |
| Bastion negative test | Rejected/expired request and unauthorized group denied, including fallback paths | Pending |
| Recovery independence | Live database, DNS and authentication traffic unaffected during exercise | Pending |
| RTO/RPO | Actual service recovery duration and known data loss measured vs approved targets | Pending |

RTO measurement: record incident/exercise start, DB available, Keycloak ready, integration validation complete and service restored. RPO measurement: compare last known committed valid change before failure with the recovered state; report actual data-loss interval rather than assuming the PITR target was achieved.

## 8. Controlled cutover and rollback (actual incident only)

Cutover is a separate approved change, led by incident commander with database and IAM sign-off.

1. Announce authentication impact and agree on the selected recovery point.
2. Freeze or isolate the original authority to prevent two identity services accepting conflicting changes.
3. Reconcile identity changes after the backup; confirm compatible issuer, TLS, signing keys, client secrets and callback configuration.
4. Switch the approved endpoint/routing or application configuration; avoid changing issuer where possible to preserve trust relationships.
5. Run smoke and negative tests, confirm emergency access and monitor errors/latency.
6. If validation fails, halt cutover and agree on rollback. Restore prior routing/configuration only if the original service and data are safe; do not blindly revert to a corrupt or compromised database.
7. Preserve both database states and logs until data reconciliation, audit and incident review are complete.

Rollback of an isolated recovery exercise is simply to keep live routing unchanged and remove only approved temporary test resources after evidence has been captured. Never delete the source database, source backup or shared secret during exercise cleanup.

## 9. Monitoring and operational ownership

| Activity | Proposed owner | Frequency |
| --- | --- | --- |
| Check latest restorable time and backup jobs | Cloud / DBA | Daily, automated alert on failure |
| Snapshot before significant changes | Change implementer | Per approved change |
| Verify secret sync, expiration and certificate alerts | Platform / IAM | Continuous |
| Check vault access, retention and recovery copies | Cloud / Security | Monthly |
| Isolated end-to-end restore exercise | Platform + DBA + IAM | Quarterly |
| Review documentation and Git revision | Platform / SRE | After changes and quarterly |

Configure RDS/AWS Backup events via EventBridge/SNS or existing alerting; alert on missing recovery points, failed jobs and retention drift. Monitor Keycloak health, DB connection errors, proxy/token errors and synthetic test authentication. Do not log credentials, access tokens or user exports in monitoring systems.

## 10. Implementation tasks and completion criteria

| Suggested Jira task | Estimate (engineering days) |
| --- | ---: |
| Inventory existing backups and live dependencies | 1 |
| Configure approved PITR retention and baseline snapshot | 1 |
| Configure AWS Backup vault/rules and notifications | 1 |
| Capture configuration, versions and secret recovery dependencies | 1 |
| Build isolated Kustomize recovery overlay | 2 |
| Exercise snapshot and PITR recovery | 1 |
| Validate console SSO and bastion auth, including negative tests | 2 |
| Automate monitoring and approved restore workflow | 2 |
| Publish runbook and record recovery exercise | 1 |
| Total (indicative) | 12 |

Completion requires approved backup settings, successful backup evidence, isolated restore results, validated dependent authentication flows, measured RTO/RPO, reviewed rollback and named operational owners. Timing is an estimate; networking, IAM, change approval and security remediation may extend delivery.

## 11. Restore exercise record template

- Change / incident ID:
- Exercise date and recovery lead:
- Source database and backup reference (restricted inventory link):
- Selected recovery point (UTC):
- Keycloak / Operator / database versions and Git commit:
- Recovery environment reference:
- DB restore start/end:
- Application ready timestamp:
- Integration tests complete:
- Measured RTO / RPO:
- Failed checks and remediation:
- Original environment impact:
- Cleanup approval and completion:
- Platform / DBA / IAM sign-off:

## 12. References

Internal evidence (supplied files; do not publish secret values or internal host identifiers):
- `keycloak.zip`: base Keycloak CR, UAT overlay, ExternalSecret, deployment guide and RDS plan.
- `console-proxy.zip`: README, ConfigMap, Deployment and Routes.
- `GUIDE-bastion-keycloak-device-flow.md`: custom PAM implementation, group checks and rollout notes.

Official references verified for the recovery approach:
- [AWS Aurora: restore from DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-restore-snapshot.html)
- [AWS Aurora: restore to a specified time](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/aurora-pitr.html)
- [AWS Aurora: create a DB cluster snapshot](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/USER_CreateSnapshotCluster.html)
- [Keycloak: importing and exporting realms](https://www.keycloak.org/server/importExport) (verify behavior against installed Red Hat build/version before execution).
