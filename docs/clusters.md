# Clusters and Connection Security

KfVisor supports multiple named cluster profiles. Each profile stores its own connection settings, security credentials, and optional integration URLs. Profiles are saved locally on your machine in the application data directory.

## Managing profiles

From the sidebar you can:

- **Add** a new profile with **+ Add**
- **Edit** an existing profile by clicking its name and selecting the edit option
- **Delete** a profile — removes only the local record, does not affect the Kafka cluster
- **Connect / disconnect** by clicking the cluster name

The sidebar shows connection state: a green dot means live, a red dot means a connection error. Once data loads, the sidebar shows the broker count and topic count below the cluster name.

## Cluster form — Connection tab

The Connection tab holds the primary connection details.

| Field | Required | Description |
| --- | --- | --- |
| Name | Yes | Display label for this profile |
| Bootstrap Servers | Yes | One or more `host:port` addresses, comma-separated |
| SASL Mechanism | — | None (default), PLAIN, SCRAM-SHA-256, SCRAM-SHA-512, AWS MSK IAM |
| Username / Password | Conditional | Appear when SASL is PLAIN or SCRAM |
| AWS Region | Conditional | Required when AWS MSK IAM is selected |
| Access Key ID / Secret | Conditional | Appear when AWS MSK IAM is selected; leave blank to use the credential chain |
| Save password | — | Store the password locally for this profile |

## Authentication

Choose the SASL mechanism that matches your cluster:

**None** — plain TCP, no credentials required.

**SASL/PLAIN** — username and password transmitted in cleartext at the protocol level. Use together with TLS if the network path is not otherwise secured.

**SASL/SCRAM-SHA-256 / SCRAM-SHA-512** — challenge-response; credentials are not transmitted in cleartext.

**AWS MSK IAM _(experimental)_** — SASL/OAUTHBEARER authentication against Amazon MSK using an AWS Signature V4 token. TLS is enforced automatically when this mechanism is selected.

Credential resolution order:
1. Explicit **Access Key ID** / **Secret Access Key** entered in the form
2. Environment variables: `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`
3. `~/.aws/credentials` file

Leave the Access Key fields blank to rely on the environment or the credentials file. **AWS Region** is always required.

> **Note:** MSK Serverless endpoints are not publicly accessible. You will need a VPN or an SSH tunnel to route traffic through a bastion host in the same VPC. See [SSH Tunnel tab](#cluster-form--ssh-tunnel-tab) below.

## Cluster form — Security tab

The Security tab controls TLS settings.

| Field | Description |
| --- | --- |
| TLS/SSL | Enable to encrypt the connection between KfVisor and the broker |
| CA Certificate | Path to a PEM file for a self-signed or internal CA |
| Client Certificate | Path to a client certificate for mutual TLS (mTLS) |
| Client Key | Path to the matching private key |
| Verify hostname | Disable SNI hostname verification (use when the broker's hostname does not match its certificate) |

All three certificate/key fields are optional. Paths reference files on your local filesystem; KfVisor reads them at connection time.

## Cluster form — Integrations tab

The Integrations tab connects optional external services to this cluster profile.

| Field | Description |
| --- | --- |
| JMX URL | Jolokia endpoint URL for server-side broker metrics |
| Kafka Connect URL | Base URL of the Kafka Connect REST API |
| Schema Registry URL | Base URL of the Schema Registry REST API |

Kafka Connect and Schema Registry each independently support:
- **Username / Password** for Basic Auth
- **CA Certificate** path for a custom CA

These are HTTP integrations. Client certificate mTLS is not supported for Kafka Connect or Schema Registry connections.

## Local storage

Profiles and settings are stored in the application data directory. The path is shown in **Settings → About**.

> **Password storage:** Passwords are never written to the local configuration file — the password fields are excluded from serialisation. All passwords are stored in the system keyring (Keychain on macOS, Secret Service on Linux, Windows Credential Manager on Windows) under the `kfvisor` service with the following keys:
>
> | Password | Keyring key |
> | --- | --- |
> | SASL (cluster) | `kfvisor / {cluster_id}` |
> | Schema Registry Basic Auth | `kfvisor / {cluster_id}:sr` |
> | Kafka Connect Basic Auth | `kfvisor / {cluster_id}:connect` |
>
> The **Save password** checkbox in the cluster form controls the SASL password only — it is stored in the keyring when the checkbox is on. Schema Registry and Kafka Connect passwords are always saved to the keyring if provided.

## Cluster form — SSH Tunnel tab

The SSH Tunnel tab lets KfVisor route all Kafka traffic through a bastion host when the cluster is not directly reachable from your machine.

| Field | Required | Description |
| --- | --- | --- |
| Enable SSH tunnel | — | Toggle to activate the tunnel for this profile |
| Bastion Host | Yes | Hostname or IP of the SSH bastion |
| Port | Yes | SSH port on the bastion (default 22) |
| Username | Yes | SSH login name |
| Auth Method | Yes | Private Key, Password, or SSH Agent |
| Private Key Path | Conditional | Path to the private key file (PEM format) |
| Passphrase | — | Passphrase for an encrypted private key; stored in the system keyring |
| Password | Conditional | SSH password (for bastions that do not support key-based auth) |

No external `ssh` binary is required — the tunnel is built in.

### Authentication methods

**Private Key** — KfVisor reads the key from the path you provide. If the key is encrypted, enter the passphrase; it is stored in the system keyring alongside other passwords.

**Password** — plain password authentication. Use this for bastions that do not accept key-based login.

**SSH Agent** — delegates authentication to the running SSH agent via `$SSH_AUTH_SOCK`. Available on macOS and Linux only; the option is hidden on Windows.

### How the tunnel works

When a tunnel is enabled, KfVisor:
1. Opens a TCP connection to the bastion
2. Authenticates with the configured method
3. Forwards a local port to the Kafka broker via an SSH channel
4. Runs all Kafka protocol traffic (including TLS and SASL) over that channel

The TLS and SASL stages in [Diagnostics](diagnostics.md) run through the tunnel once the SSH steps pass.

## Network requirements

KfVisor connects from your machine directly to the cluster. The broker addresses in Bootstrap Servers must be reachable from your computer on the advertised listener ports.

If the cluster is behind a private network, use an SSH tunnel (see [SSH Tunnel tab](#cluster-form--ssh-tunnel-tab) above) or ensure the network is reachable via VPN before connecting.

KfVisor does not require any server-side changes to Kafka, Schema Registry, or Kafka Connect.

---

**Next:** [Topics and Configuration](topics.md)
