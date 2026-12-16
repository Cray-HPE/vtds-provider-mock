# vtds-provider-mock

A mock Provider Layer implementation for the Virtual Test Development
System (vTDS), used for testing other layers and the vTDS Core.

## Description

This layer provides the Provider API without creating anything. It
reads the Provider configuration and answers questions about Virtual
Blades, Blade Interconnects and secrets from that configuration, but it
does not deploy a project, instances, networks or secrets anywhere. It
is typically combined with the mock Platform, Cluster and Application
layers to form an all-mock stack (see `vtds-mock.yaml` in
[vtds-configs](https://github.com/Cray-HPE/vtds-configs)), which lets
you exercise the vTDS Core, configuration merging and the layer
lifecycle quickly and at no cost.

### Lifecycle behavior

| Operation  | Behavior                                              |
|------------|-------------------------------------------------------|
| `prepare`  | prints `Preparing vtds-provider-mock`                 |
| `validate` | prints `Validating vtds-provider-mock`                |
| `deploy`   | prints `Deploying vtds-provider-mock`                 |
| `remove`   | prints `Removing vtds-provider-mock`                  |

`validate`, `deploy` and `remove` raise an error if `prepare` has not
been called first. Nothing else happens in any of them.

### What the mock supports

- **Virtual Blades:** blade classes, blade counts, host names, blade
  IP addresses on the (single) Blade Interconnect of each class and the
  name of each class's SSH key secret are all served from the
  configuration.
- **Blade Interconnects:** names and IPv4 CIDRs from the configuration.
- **Connections:** `connect_blade(s)` and `ssh_connect_blade(s)` return
  connection objects. `copy_to`, `copy_from` and `run_command` do not
  copy or run anything; they only log an `INFO:` message to standard
  error describing what would have been done (with `run_command`
  rendering the command template). Application layers that run commands
  on blades therefore appear to succeed without doing any work.
- **Secrets:** secrets are kept in memory for the life of one vTDS
  command. `store` fails for undeclared secrets, `read` returns `None`
  for a declared secret that has not been stored, and `remove` discards
  all of them. Nothing is persisted, so a value stored during `deploy`
  is not available to a later command.

### Known limitations

Every Provider API method has at least a minimal implementation. The
remaining limitations are real; code that depends on them will not
behave as it would against a real Provider layer.

- `SiteConfig.system_name()`, `site_ntp_servers()` and
  `site_dns_servers()` return values from the `project` section of the
  configuration (see below); the defaults are placeholders.
- `ssh_connect_blade()` and `ssh_connect_blades()` do not fail if the
  SSH key files
  `<build-dir>/blade_ssh_keys/<secret-name>/id_rsa[.pub]` do not
  exist, but `blade_ssh_key_paths()` still returns those paths. The mock
  never creates the files.

- A blade class supports exactly one Blade Interconnect (as in the GCP
  Provider).
- Provider configuration is not validated beyond the fields the API
  calls actually read.

## Configuration

The base configuration includes a `project` section that backs the Site
Configuration API: `project.base_name` (system name, default
`mock-system`), `project.site.ntp.AF_INET` and
`project.site.dns.AF_INET` (placeholder NTP and DNS servers).

The base configuration declares one Blade Interconnect, one blade class
of three blades and one SSH key secret:

```yaml
provider:
  blade_interconnects:
    mock_interconnect:
      network_name: mock-interconnect
      ipv4_cidr: 10.255.0.0/16
  virtual_blades:
    mock_blade:
      count: 3
      hostnames:
        - mock-001
        - mock-002
        - mock-003
      blade_interconnect:
        name: mock-interconnect
        ip_addrs:
        - 10.255.0.1
        - 10.255.0.2
        - 10.255.0.3
      ssh_key_secret: mock-ssh-secret
  secrets:
    mock_ssh_secret:
      name: mock-ssh-secret
```

Interconnects are looked up by `network_name` (`mock-interconnect`), not
by their key (`mock_interconnect`); other layers' configurations must
use the hyphenated name.

## Using the layer

The layer requires Python 3.10 or later and is published on PyPI.
Select it as the Provider Layer in your vTDS core configuration.

From PyPI:

```yaml
core:
  layers:
    provider:
      package: vtds-provider-mock
      module: vtds_provider_mock
      source_type: pypi
      metadata:
        version: null    # null means the latest release
```

From GitHub:

```yaml
core:
  layers:
    provider:
      package: vtds-provider-mock
      module: vtds_provider_mock
      source_type: git
      metadata:
        url: "git@github.com:Cray-HPE/vtds-provider-mock.git"
        version: null    # null means the main branch
```
