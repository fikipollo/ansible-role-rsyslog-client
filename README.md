# Rsyslog Client Role

A standalone Ansible role for forwarding system logs to a remote syslog
receiver. TLS over TCP is enabled by default; unencrypted TCP and UDP are
also supported.

The role can be used in any Ansible project. It does not depend on a specific
inventory layout, project enablement flags, or a companion receiver role.
Configure the receiver separately using your preferred tooling.

## Requirements

- Debian/Ubuntu clients with APT and systemd.
- Privilege escalation on managed clients (`become: true`).
- A working system rsyslog configuration that includes `/etc/rsyslog.d/*.conf`
  and loads the required local input modules.
- A receiver listening on the selected protocol and port.
- For TLS, a trusted CA certificate or the receiver's self-signed certificate.
- When automatic certificate retrieval is enabled, Ansible controller access
  to the certificate source host using its inventory connection settings.
  Clients do not need SSH access to the receiver.

The role installs `rsyslog` and, for TLS, `rsyslog-gnutls`. Its default file
ownership assumes the Debian/Ubuntu `syslog` user and `adm` group.

## Installation

Place this role's directory at `roles/ansible-role-rsyslog-client/` in your
Ansible project, or in a directory included in Ansible's `roles_path`.

## Quick Start

Set `rsyslog_client_server_host` explicitly for your environment. It has no
default destination, and the role fails before making changes if it is
missing or blank. All hostnames and addresses below are examples.

Example inventory:

```ini
[log_clients]
app01 ansible_host=192.0.2.20 ansible_user=deploy

[log_receivers]
log-receiver ansible_host=192.0.2.10 ansible_user=deploy
```

Example playbook (`logging.yml`):

```yaml
---
- name: Configure encrypted log forwarding
  hosts: log_clients
  become: true
  roles:
    - role: ansible-role-rsyslog-client
      vars:
        rsyslog_client_server_host: logs.example.com
        rsyslog_client_server_port: 6514
        rsyslog_client_tls_auth_mode: x509/name
        rsyslog_client_cert_source_host: log-receiver
        rsyslog_client_cert_source_file: /etc/ssl/certs/logging-ca.pem
        rsyslog_client_keep_local_logs: true
```

Before running, configure the receiver and place its CA certificate at the
source path. Clients must resolve and reach `logs.example.com`, and the
receiver certificate must match that name when using `x509/name`.

```bash
ansible-playbook -i inventory.ini logging.yml
```

The role runs whenever it is included. To make it optional, apply your own
`when` condition to an `include_role` task in the calling playbook.

## Configuration

See [defaults/main.yml](defaults/main.yml) for the complete variable definitions.

### Connection and TLS

| Variable | Default | Purpose |
| --- | --- | --- |
| `rsyslog_client_server_host` | `null` (required) | Receiver hostname or IP address |
| `rsyslog_client_server_port` | `6514` | Receiver port |
| `rsyslog_client_protocol` | `tls` | `tls`, `tcp`, or `udp` |
| `rsyslog_client_tls_enabled` | `true` | Enable TLS over TCP |
| `rsyslog_client_tls_auth_mode` | `x509/certvalid` | Certificate authentication mode |
| `rsyslog_client_tls_ca_file` | `{{ rsyslog_client_cert_dir }}/ca-cert.pem` | Trust certificate on each client |
| `rsyslog_client_tls_cert_file` | `null` | Pre-provisioned client certificate for mutual TLS |
| `rsyslog_client_tls_key_file` | `null` | Pre-provisioned client private key for mutual TLS |

`x509/certvalid` validates the certificate chain but does not check the
receiver's hostname. Use `x509/name` to also match the certificate against
`rsyslog_client_server_host`, as in the quick start.

When `rsyslog_client_tls_enabled` is true, forwarding uses TLS over TCP
regardless of `rsyslog_client_protocol`. For unencrypted TCP or UDP, explicitly
disable TLS and select the protocol and receiver port.

### Certificates

| Variable | Default | Purpose |
| --- | --- | --- |
| `rsyslog_client_manage_certs` | `true` | Retrieve the trust certificate through Ansible |
| `rsyslog_client_cert_source_host` | `null` | Source inventory host; falls back to the receiver hostname |
| `rsyslog_client_cert_source_file` | `null` (required for automatic retrieval) | Trust certificate path on the source host |
| `rsyslog_client_cert_dir` | `/etc/rsyslog.d/certs` | Certificate directory created on clients |
| `rsyslog_client_cert_owner` | `syslog` | Trust certificate owner |
| `rsyslog_client_cert_group` | `adm` | Trust certificate group |
| `rsyslog_client_cert_mode` | `"0644"` | Trust certificate permissions |

Automatic retrieval uses Ansible delegation and the source host's inventory
connection variables, including SSH host-key verification. The trust
certificate is refreshed on each run, and changes notify an rsyslog restart.
Retrieval failures stop the play.

For a CA-signed receiver, retrieve the CA certificate or CA bundle, not just
the receiver's leaf certificate. For a self-signed receiver, retrieve its
certificate as the trust anchor. Set the source path to match your receiver;
no particular receiver directory layout is required. When TLS and automatic
retrieval are enabled, a missing or blank source path fails validation before
packages or files are changed.

### Forwarding and Queues

| Variable | Default | Purpose |
| --- | --- | --- |
| `rsyslog_client_forward_all` | `true` | Forward all messages processed by this configuration |
| `rsyslog_client_keep_local_logs` | `false` | Allow subsequent local logging rules to process messages |
| `rsyslog_client_local_log_file` | `null` | Optional extra local copy when keeping local logs |
| `rsyslog_client_queue_enabled` | `true` | Enable a disk-assisted forwarding queue |
| `rsyslog_client_queue_type` | `linkedlist` | Queue type |
| `rsyslog_client_queue_max_disk_space` | `500M` | Disk limit for queued messages |
| `rsyslog_client_queue_save_on_shutdown` | `"on"` | Save queued messages during orderly shutdown |
| `rsyslog_client_work_dir` | `/var/spool/rsyslog` | Queue spool directory |
| `rsyslog_client_retry_count` | `5` | Forwarding retry count; `-1` retries indefinitely |
| `rsyslog_client_retry_interval` | `30` | Retry interval in seconds |
| `rsyslog_client_config_file` | `/etc/rsyslog.d/50-remote-syslog.conf` | Managed forwarding configuration |

With `rsyslog_client_keep_local_logs: false`, a `stop` instruction prevents
subsequent rules from processing forwarded messages. It does not delete
existing logs or prevent earlier rules from writing local copies. Rule order
depends on the system configuration and the managed file's priority.

Queues buffer temporary interruptions but do not guarantee lossless delivery:
disk limits, retry limits, crashes, and transport behavior still matter.
The role does not configure receiver-side storage, routing, or retention.

## Other Deployment Options

### Pre-provisioned Trust Certificate

If the receiver is not accessible to Ansible, deploy the trust certificate
from the controller before running the role:

```yaml
---
- name: Configure TLS with a controller-managed CA
  hosts: log_clients
  become: true
  vars:
    rsyslog_client_server_host: logs.example.com
    rsyslog_client_manage_certs: false
    rsyslog_client_tls_ca_file: /etc/rsyslog.d/certs/ca-cert.pem
    rsyslog_client_tls_auth_mode: x509/name
  pre_tasks:
    - name: Create trust certificate directory
      ansible.builtin.file:
        path: /etc/rsyslog.d/certs
        state: directory
        owner: root
        group: root
        mode: "0755"

    - name: Deploy trusted CA certificate
      ansible.builtin.copy:
        src: files/logging-ca.pem
        dest: "{{ rsyslog_client_tls_ca_file }}"
        owner: root
        group: root
        mode: "0644"
  roles:
    - ansible-role-rsyslog-client
```

The trust file must exist before the role runs. The role sets its ownership
and permissions even when automatic retrieval is disabled. If you rotate
certificates through external tasks, also arrange an rsyslog restart after
the update.

### Mutual TLS

Provision a client certificate and matching private key on each client before
running the role, then set:

```yaml
rsyslog_client_tls_cert_file: /etc/rsyslog.d/certs/client-cert.pem
rsyslog_client_tls_key_file: /etc/rsyslog.d/certs/client-key.pem
```

The role references these files but does not issue, distribute, or set
permissions on client certificates and private keys. Protect private keys,
ensure rsyslog can read them, and configure the receiver to trust their CA.

### Unencrypted TCP or UDP

For TCP:

```yaml
rsyslog_client_server_host: logs.example.com
rsyslog_client_server_port: 514
rsyslog_client_protocol: tcp
rsyslog_client_tls_enabled: false
```

For UDP, use the same settings with `rsyslog_client_protocol: udp`.
Neither option encrypts logs or authenticates the receiver; UDP also lacks
transport-level delivery guarantees. Use TLS for sensitive logs.

## Validation and Troubleshooting

The role runs `rsyslogd -N1` and fails on configuration errors before its
restart handler restarts the service. Changes to other rsyslog configuration
files can also cause this validation to fail.

On a client:

```bash
sudo rsyslogd -N1
sudo systemctl status rsyslog
sudo journalctl -u rsyslog -f
logger -t forwarding-test "Test centralized logging"
```

Check for the test message at the destination configured on your receiver.
This role does not assume any receiver log directory structure.

To check the TLS endpoint and hostname:

```bash
openssl s_client -connect logs.example.com:6514 \
  -servername logs.example.com \
  -CAfile /etc/rsyslog.d/certs/ca-cert.pem \
  -verify_hostname logs.example.com -verify_return_error
```

For mutual TLS, additionally supply the client certificate and key using
`-cert` and `-key`. If a connection fails, check DNS, routing, receiver listener
settings, certificate validity, and outbound/inbound firewall rules. This role
does not manage firewalls.

## Tags

| Tag | Tasks |
| --- | --- |
| `rsyslog-client-install` | Install packages |
| `rsyslog-client-certs` | Retrieve and set permissions on the trust certificate |
| `rsyslog-client-config` | Create the queue directory and deploy forwarding configuration |
| `rsyslog-client-service` | Enable and start the service |
| `rsyslog-client-verify` | Validate configuration and report service status |

Run the complete role for initial deployment; individual tags assume their
prerequisites are already in place. Omitting the role on a later run does not
remove an existing forwarding configuration.

## Tests

The focused validation tests require only Ansible and run locally without
installing packages or changing services. From this role's directory:

```bash
ANSIBLE_ROLES_PATH=.. ansible-playbook -i localhost, tests/validate.yml
```

They cover missing or blank deployment settings, explicit certificate
retrieval, pre-provisioned certificates, and non-TLS forwarding.

## References

- [Rsyslog documentation](https://www.rsyslog.com/doc/)
- [Ansible role documentation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_reuse_roles.html)
- [Ansible delegation documentation](https://docs.ansible.com/ansible/latest/playbook_guide/playbooks_delegation.html)
