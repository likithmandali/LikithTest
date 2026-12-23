# Keycloak – Current Implementation and Architecture

| Document control | Details |
| --- | --- |
| Status | Draft – repository-based architecture, live validation pending |
| Version | 1.0 |
| Owner | Platform / SRE team (proposed) |
| Audience | Platform Engineering, Cloud Infrastructure, IAM, Security and application teams |
| Related document | Keycloak – Backup and Restore Runbook |

> This page describes the supplied implementation, not a proposed replacement architecture. Repository configuration and documented rollout results are distinguished from independently verified live state. Hostnames, IP addresses, AWS resource identifiers and credentials are intentionally omitted; use the restricted environment inventory for those values.

## 1. Purpose

Keycloak provides a centralized identity platform for OpenShift console SSO and Linux bastion authentication. It allows users, groups, credentials, authentication flows and identity policies to be managed centrally rather than duplicating them across infrastructure services.

The solution has two authentication paths:
- OpenShift console: OpenID Connect (OIDC) authorization code flow.
- Bastion SSH: OAuth 2.0 Device Authorization Grant through a custom Linux PAM module.

Keycloak authenticates identities and supplies claims. OpenShift enforces cluster and namespace authorization with RBAC; the bastion PAM module checks group membership, and SSHD/Linux enforce local account and session rules.

## 2. High-level architecture

```text
CONSOLE ACCESS (HTTPS)
Laptop / browser
    |
Public hostname / external ingress
    |  UAT and PROD: Cloudflare DNS/WAF front end
    |  DEV: external router without Cloudflare
    v
OpenShift Routes --> console-proxy Service (:8080)
    |
OpenResty (NGINX + Lua)
    |----------------------> Console Service (:443)
    |----------------------> OpenShift OAuth Service (:6443)
    |----------------------> Token endpoint proxy
                                      |
                                      v
                          Shared UAT Keycloak endpoint
                                      ^
                                      |
BASTION ACCESS (SSH + HTTPS)
Laptop terminal --> existing jump host --> bastion SSHD
                                              |
                                         Custom PAM
                                              |
                                  HTTPS device/token/UserInfo
Browser verification URL --------------------> Keycloak

IDENTITY PLATFORM
Red Hat Keycloak Operator --> Keycloak custom resource / workload
                                  |              ^
                                  v              |
                           Aurora PostgreSQL    Kubernetes Secret
                                                 ^
                                                 |
                             AWS Secrets Manager + External Secrets
```

The diagram is logical. The specific token request may traverse a dedicated Route and OpenResty location; general Keycloak login and discovery requests can use its own Route. SSH traffic does not traverse the HTTP console proxy.

## 3. Components and responsibilities

| Component | Role in implementation |
| --- | --- |
| Keycloak Operator | Installs and reconciles the Keycloak application workload |
| Keycloak custom resource (CR) | Desired replicas, database, hostname, resource limits and HTTP/TLS configuration |
| AWS Aurora PostgreSQL | Persistent identity and realm configuration |
| AWS Secrets Manager / External Secrets | Synchronizes database credentials into Kubernetes |
| Realm | Logical boundary for users, groups, clients and authentication policy |
| Console OIDC client | Confidential client used by OpenShift OAuth |
| Bastion device client | Public client using device authorization |
| OpenShift OAuth | External identity provider integration and OpenShift session/token issuance |
| OpenShift RBAC | Cluster and namespace permission enforcement |
| OpenShift ingress and Routes | External hostname and path routing |
| OpenResty | NGINX-based reverse proxy with embedded Lua |
| Token proxy | Dedicated Route and NGINX/Lua location for token exchange; not a separate application |
| SSH jump host | Existing network transit and authentication mechanism |
| Custom PAM module | Integrates Keycloak device authorization with Linux SSHD |

## 4. Keycloak infrastructure and operator deployment

### 4.1 Deployment model

The repository uses Kustomize base resources and environment-specific overlays. The base defines the namespace, OperatorGroup, OLM Subscription, Keycloak CR, realm/client resources, identity provider integration and RBAC. DEV and UAT overlays supply environment-specific database endpoints, Routes and secret dependencies. The PROD Keycloak overlay contains RBAC only because its console is designed to consume the shared UAT identity provider.

The supplied Subscription selects the Red Hat Build of Keycloak stable-v24 channel with automatic install-plan approval. The base and UAT patch specify one Keycloak instance. These are repository settings, not a live version or replica inventory.

### 4.2 What the Operator does — and does not do

The Operator reconciles the Keycloak CR into application resources. It is not, by itself, sufficient to integrate an application with Keycloak.

| Setup layer | Required configuration |
| --- | --- |
| Infrastructure | Install Operator; create Keycloak CR; connect database; configure secrets, service and Route |
| Identity | Create or restore realm; configure users, groups, roles and browser authentication flows |
| Console client | Register confidential OIDC client; configure callbacks and identity claims |
| Managed OpenShift | Register OIDC identity provider using issuer, client ID/secret and claim mappings; configure RBAC |
| Console networking | Deploy OpenResty, proxy Routes, token-proxy Route and Service affinity |
| Bastion | Register public device-flow client and group mapper; install custom PAM and configure SSHD/PAM |
| Validation | Test successful and denied authentication for each intended environment |

The UAT guide documents manual creation of authentication-flow executions and some client configuration due to import limitations. Managed-service IDP settings are documented as registered through the ROSA CLI rather than relying solely on a raw OAuth CR patch. Confirm the actual supported procedure and capture manual dependencies in Git or approved automation.

### 4.3 Database and credentials

Aurora PostgreSQL stores persistent users, groups, realm and client settings, authentication configuration and other Keycloak database state. Keycloak connects to PostgreSQL on port 5432. The database is external to the application workload.

The credential path is:

1. AWS Secrets Manager stores the database username/password.
2. A Kubernetes ServiceAccount is associated with an authorized IAM role.
3. The SecretStore defines AWS Secrets Manager and JWT-based authentication.
4. ExternalSecret retrieves the designated properties and synchronizes them into a Kubernetes Secret.
5. The Keycloak CR references that Secret for DB authentication.

The documented refresh interval is 30 minutes. Successful synchronization does not guarantee automatic application reload after rotation; test this separately. Do not include credential values in Confluence or Git.

## 5. Keycloak identity configuration

A realm groups the application users, groups, policies and registered clients. The master realm manages Keycloak administration; the application realm serves the integration.

| Setting | Console client | Bastion client |
| --- | --- | --- |
| Client type | Confidential | Public |
| Client secret | Required | Not required |
| Standard authorization code flow | Enabled | Disabled |
| Device authorization | Not the console login flow | Enabled |
| Direct access grants | Enabled in supplied console client manifest; verify need | Disabled |
| Claims | Username, email/name and group claims as configured | Group membership mapper for tokens/UserInfo |
| Authorization enforcement | OpenShift local RBAC | PAM group allowlist and Linux account/session policy |

The realm contains custom browser authentication flows. OTP is optional in the supplied base flow; do not claim MFA is mandatory for every user. The UAT guide describes an additional training-specific flow. Verify live bindings and requirements before documenting enforceable policy.

The same identity group can have different permissions in different environments because each OpenShift cluster has its own RoleBindings and ClusterRoleBindings. The bastion module uses a group allowlist rather than mapping different groups to distinct Linux roles.

## 6. Networking – how the user reaches the console

The native console and OAuth endpoints are not intended to be directly accessible from the external user's laptop in the documented design. The reverse proxy provides the externally accessible application path.

| Environment | Documented public entry path | Identity dependency |
| --- | --- | --- |
| DEV | External ingress router on the external cluster domain; DEV proxy configuration states no Cloudflare | Shared UAT Keycloak |
| UAT | Public hostname through Cloudflare and public ingress | Locally hosted shared Keycloak |
| PROD | Cloudflare/public hostname and external ingress router | Shared UAT Keycloak; cross-environment HTTPS egress required |

Request path: laptop browser -> HTTPS public hostname -> applicable ingress/router -> matching OpenShift Route -> console-proxy Service on 8080 -> OpenResty pod -> internal console or OAuth Service.

Routes expose paths under /rosa/ to accommodate the documented external URL layout and WAF restrictions. The precise DNS origin, load balancer, WAF rules, firewall/security groups and source network reachability must be confirmed with the networking team. Do not assume all environments share the same edge architecture.

## 7. OpenResty reverse proxy

OpenResty runs inside the cluster as a documented single-replica deployment. Its NGINX configuration and Lua scripts are embedded in the console-proxy ConfigMap.

### 7.1 Routes and backend mapping

| Incoming path | Destination / purpose |
| --- | --- |
| /rosa/admin/ | Internal console Service; UI |
| /rosa/admin/api/ | Console API, including WebSocket handling |
| /rosa/admin/static/ and locales | Static resources and localization |
| /rosa/oauth/ | OpenShift OAuth Service |
| /rosa/login/ | OpenShift login form |
| /rosa/oauth2callback/ | OpenShift OIDC callback |
| /rosa/keycloak/ | General Keycloak Route; login/discovery and other requests |
| /rosa/keycloak/.../openid-connect/token | Dedicated token-proxy location; more specific path |
| /api/ | Console API fallback |

### 7.2 What Lua does

Lua is explicitly present in the supplied ConfigMaps. It is not a future enhancement.

| Directive / mechanism | Function |
| --- | --- |
| header_filter_by_lua_block | Intercepts and rewrites Location response headers, redirect URIs and relative paths |
| header_filter_by_lua_block | Modifies Set-Cookie path from /api to / to support the proxied console layout |
| access_by_lua_block | Reads and modifies the token POST body, specifically redirect_uri |
| NGINX proxy_pass / proxy_redirect / sub_filter | Forwards backend traffic and rewrites URLs and selected HTML/JS content |

OpenResty is a traffic translation layer, not the identity provider. Credentials are validated by Keycloak (or the chosen OpenShift identity provider).

### 7.3 Console session handling

The proxy README documents Service DNS-based upstream routing and ClientIP session affinity on the console Service with a configured timeout of 10,800 seconds. This replaces earlier hardcoded pod IP and ip_hash approaches. Affinity helps avoid routing login-related requests to a console replica without the corresponding session. Since traffic passes through the proxy, affinity may be based on the proxy source IP; validate failover behavior before adding proxy replicas.

The README identifies the token-proxy Route, API fallback Route and Service affinity as manual configuration steps. Verify these are present and admitted in each intended environment; the existence of a ConfigMap alone does not establish that traffic uses it.

## 8. Token proxy – purpose and implementation

The token proxy exists to solve a redirect URI mismatch introduced by the public URL translation.

The OpenShift OAuth server generates a native callback URL. OpenResty rewrites the browser-facing authorization redirect to a reachable public URL. During the subsequent server-to-server token exchange, OpenShift may still send its original internal callback URI. Keycloak requires the authorization and token exchange redirect URIs to match.

| Step | redirect_uri |
| --- | --- |
| Browser authorization after rewrite | https://PUBLIC-HOST/rosa/oauth2callback/keycloak |
| Token request before rewrite | https://INTERNAL-OAUTH-HOST/oauth2callback/keycloak |
| Token request after Lua rewrite | https://PUBLIC-HOST/rosa/oauth2callback/keycloak |

The dedicated token Route is more specific than the general Keycloak Route. OpenResty reads the POST body (ngx.req.read_body / ngx.req.get_body_data), rewrites the matching encoded redirect_uri and sets the new body (ngx.req.set_body_data). It forwards the request to Keycloak, which validates the code, client credentials and callback before issuing tokens.

UAT's base configuration targets the internal Keycloak HTTPS service; DEV and PROD proxy configurations target the shared service via its public endpoint. Verify which route intercepts cross-environment token exchange and the actual routing of requests. Device-flow token requests do not use an authorization-code redirect_uri; they must pass through without an unintended transformation.

The proxy does not generate, sign or validate Keycloak identity tokens itself.

## 9. End-to-end console SSO sequence

1. The user opens the public console URL (/rosa/admin/).
2. The applicable ingress and Route send the request to OpenResty, which forwards to the internal console.
3. The console initiates OpenShift OAuth login. The proxy ensures the browser uses the external path.
4. The user selects Keycloak as the identity provider.
5. OpenShift OAuth generates an OIDC authorization request. OpenResty rewrites the redirect URI to the public callback.
6. The browser reaches Keycloak through the Keycloak Route; Keycloak authenticates the user and applies the configured MFA policy.
7. Keycloak redirects the browser to the public callback with an authorization code; OpenResty forwards it to the internal OAuth callback.
8. OpenShift OAuth sends a backend token request. The token proxy corrects the redirect URI and forwards it to Keycloak.
9. Keycloak issues OIDC tokens; OpenShift obtains identity/group claims and completes its own OAuth flow.
10. The console establishes its session; proxy cookie rewriting and affinity support subsequent requests.
11. OpenShift RBAC grants only the permissions associated with the user's recognized groups and configured role bindings.

Authentication success does not guarantee permission to administer the cluster. OpenShift access credentials and Keycloak tokens are distinct.

## 10. Bastion SSH authentication

### 10.1 SSH network path

Laptop terminal -> existing SSH jump host -> bastion SSHD, using SSH port 22. The existing jump host continues its own authentication mechanism. The supplied guide does not establish how a laptop obtains network reachability to that gateway; confirm corporate network/VPN requirements. It does not mean bastion SSH is exposed through public HTTP ingress.

In parallel, the bastion PAM module and user's browser need HTTPS reachability to the Keycloak endpoint. KC controls authentication at the Linux authentication layer; it does not transport SSH traffic.

### 10.2 Keycloak and Linux configuration

The bastion client is configured as a public OIDC client with Device Authorization Grant enabled, standard and direct access grants disabled, and a group membership mapper. The custom PAM module is written in C, built as a shared library and installed in the Linux PAM module directory. It uses PAM conversation functions, libcurl for HTTP and Jansson for JSON parsing.

The documented SSHD configuration enables keyboard-interactive authentication; Phase 2 intends to disable public-key authentication at the bastion. PAM invokes the device module and performs group checks against the allowed list. The existing guide uses a sufficient PAM rule followed by password-auth; this can permit fallback depending on effective configuration.

### 10.3 Device authorization sequence

1. The user connects through the existing jump host to the bastion.
2. SSHD invokes custom PAM as part of keyboard-interactive authentication.
3. PAM sends POST /protocol/openid-connect/auth/device with the public client ID.
4. Keycloak returns a device_code, user_code, verification URI and polling interval.
5. PAM displays the URL/code in the terminal; the user opens the browser, authenticates and approves the device request.
6. After pressing Enter, PAM polls POST /protocol/openid-connect/token using the device code. The configured initial interval is five seconds and module polling timeout is 300 seconds.
7. Keycloak returns an access token upon successful approval; PAM calls GET /protocol/openid-connect/userinfo with the token.
8. PAM checks the authenticated user's groups against the configured allowlist.
9. The module returns PAM_SUCCESS or PAM_AUTH_ERR. SSHD establishes the session only if the complete authentication/account/session policy permits it.

The user's Keycloak password is entered in the browser, not passed to the bastion as an SSH password. The shared local Linux account means individual identity is known at authentication time but command attribution requires additional auditing. Group removal affects subsequent Keycloak-based authentication; existing sessions are not automatically terminated by the current module.

## 11. Logical network ports

| Source | Destination | Port / protocol |
| --- | --- | --- |
| Laptop browser | Public console / Keycloak hostname | 443 HTTPS |
| Router / Route | OpenResty Service | 8080 HTTP (edge termination) |
| OpenResty | Console Service | 443 HTTPS |
| OpenResty | OpenShift OAuth Service | 6443 HTTPS |
| UAT token proxy | Keycloak Service | 8443 HTTPS |
| General UAT Keycloak Route | Keycloak HTTP target | HTTP service port; verify effective service |
| DEV/PROD proxy and bastion | Shared Keycloak endpoint | 443 HTTPS |
| Laptop / jump host | Next SSH hop | 22 SSH |
| Keycloak | Aurora PostgreSQL | 5432 PostgreSQL |

These are logical service ports from the documented design, not validated firewall rules or an authorization to open network access. UAT's general Route uses edge termination, so its internal HTTP hop is not end-to-end TLS.

## 12. Documented rollout status

| Area | Evidence / status |
| --- | --- |
| UAT Keycloak | Documented deployment; shared identity service |
| Original DEV Keycloak | Earlier deployment documented; current running status unknown |
| DEV console | Shared IdP/proxy configuration present |
| UAT console | Documented successful implementation |
| PROD console | Draft specification with successful validation entries, including token exchange and dashboard; reconcile status with team |
| PROD Keycloak | No separate instance in PROD overlay |
| DEV bastion | Guide reports Phase 1 in opening and Phase 2 live later; verify effective SSHD/PAM settings |
| UAT bastion | Pending in guide |
| NCID identity federation | Draft proposal/prerequisites pending; not treated as current deployment |

## 13. Operational support and validation

Use these read-only checks in the approved environment. Review context and protect any sensitive output.

```bash
oc whoami
oc config current-context
oc get keycloak -A
oc get subscription,csv -n "$KC_NAMESPACE"
oc get pods,svc,route -n "$KC_NAMESPACE"
oc get externalsecret,secretstore -n "$KC_NAMESPACE"
oc get deployment,svc,route -n "$PROXY_NAMESPACE"
oc get oauth cluster
oc get svc console -n "$PROXY_NAMESPACE" -o jsonpath='{.spec.sessionAffinity}'
```

On the bastion, authorized administrators can inspect effective SSHD settings with sshd -T, PAM configuration and protected authentication logs. Confirm the actual compiled module version and deployed configuration rather than inferring from source alone.

| Symptom | First investigation |
| --- | --- |
| Public console URL unreachable | DNS, ingress admission, route/service endpoints, proxy readiness |
| Identity provider missing | OpenShift OAuth/managed IDP registration |
| Keycloak login unreachable | Keycloak Route, application readiness, database availability |
| Login succeeds but callback/token exchange fails | Redirect URI, token Route, Lua rewrite, client secret and issuer |
| Console loops after login | Cookie rewriting, console Service affinity and upstream reachability |
| Login succeeds but operations denied | Group claim and environment RBAC |
| SSH reaches bastion but prompts fail | SSHD keyboard-interactive, PAM module and dependencies |
| Device approval succeeds but access denied | Token/UserInfo, group mapper and Linux account policy |
| Multiple environments cannot authenticate | Shared Keycloak, database, public endpoint and token-proxy dependencies |

Do not use destructive changes to troubleshoot before isolating the failing layer.

## 14. Known gaps and follow-up

These are findings or questions from the supplied source, not verified production vulnerabilities.

| Area | Documented concern / action to verify |
| --- | --- |
| Availability | One configured Keycloak and proxy replica; shared identity dependency. Validate HA and cross-environment recovery requirements. |
| Security | PAM and proxy upstream TLS verification disabled in supplied code/config; validate trusted certificate chain and server identity. |
| Access policy | PAM password fallback may remain; validate fail-closed behavior and independent emergency access. |
| Credentials | Documentation/exports may contain sensitive material; review, rotate exposed secrets and restrict access. |
| MFA and client settings | Optional OTP, broad callback references and direct access grants need review. |
| Configuration drift | Manual token Routes, affinity, client/realm settings and managed IDP registration require inventory and automation. |
| Audit | Shared Linux account and local PAM log path limit attribution; evaluate protected centralized logging and individual access. |
| Networking | Confirm edge load balancers, ingress/WAF rules, jump-host connectivity and cross-environment egress. |
| Disaster recovery | Aurora backups, secrets, versions, Keycloak restoration and integration validation need tested runbook. See companion Backup and Restore page. |
| Rollout | Confirm current DEV and PROD console status and bastion integration phases. |

## 15. Source map

- keycloak.zip: base/subscription.yaml, base/keycloak.yaml, base/keycloakrealm.yaml, base/rosa-console-oidc-client.yaml, base/rosa-oauth-identity-provider.yaml, environment Kustomize overlays, UAT deployment guide and console SSO specifications.
- console-proxy.zip: README.md, base/configmap.yaml, base/deployment.yaml, base/service.yaml, base/route.yaml and DEV/PROD overlays.
- GUIDE-bastion-keycloak-device-flow.md: client configuration, C source, PAM/SSHD integration, device flow and deployment notes.
- Companion documentation: Keycloak Current Implementation Detailed slide; Keycloak Backup and Restore Runbook.

## 16. Review checklist

- [ ] Confirm active Keycloak location, Operator/image version, replicas and database configuration.
- [ ] Confirm DEV/UAT/PROD issuer, client configuration, claims and RBAC.
- [ ] Confirm public ingress, token-proxy Route, OpenResty ConfigMap revision and session affinity per environment.
- [ ] Confirm bastion access topology, device-flow client and effective SSHD/PAM policy.
- [ ] Verify positive and negative authentication tests, including MFA and unauthorized groups.
- [ ] Reconcile rollout-status contradictions and obtain Platform, IAM and networking sign-off.
- [ ] Link approved backup/restore and security improvement tickets.

This document should be updated after live validation, not treated as an independently verified as-built inventory until that review is complete.
