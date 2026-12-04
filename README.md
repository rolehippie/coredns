# coredns

[![Source Code](https://img.shields.io/badge/github-source%20code-blue?logo=github&logoColor=white)](https://github.com/rolehippie/coredns)
[![General Workflow](https://github.com/rolehippie/coredns/actions/workflows/general.yml/badge.svg)](https://github.com/rolehippie/coredns/actions/workflows/general.yml)
[![Readme Workflow](https://github.com/rolehippie/coredns/actions/workflows/docs.yml/badge.svg)](https://github.com/rolehippie/coredns/actions/workflows/docs.yml)
[![Galaxy Workflow](https://github.com/rolehippie/coredns/actions/workflows/galaxy.yml/badge.svg)](https://github.com/rolehippie/coredns/actions/workflows/galaxy.yml)
[![License: Apache-2.0](https://img.shields.io/github/license/rolehippie/coredns)](https://github.com/rolehippie/coredns/blob/master/LICENSE)
[![Ansible Role](https://img.shields.io/badge/role-rolehippie.coredns-blue)](https://galaxy.ansible.com/rolehippie/coredns)

Ansible role to install and configure CoreDNS server.

## Sponsor

Building and improving this Ansible role have been sponsored by my current and previous employers like **[Cloudpunks GmbH](https://cloudpunks.de)** and **[Proact Deutschland GmbH](https://www.proact.eu)**.

## Table of contents

- [Requirements](#requirements)
- [Default Variables](#default-variables)
  - [coredns_arch](#coredns_arch)
  - [coredns_default_zones](#coredns_default_zones)
  - [coredns_download](#coredns_download)
  - [coredns_extra_zones](#coredns_extra_zones)
  - [coredns_general_config](#coredns_general_config)
  - [coredns_general_enabled](#coredns_general_enabled)
  - [coredns_general_name](#coredns_general_name)
  - [coredns_general_plugins](#coredns_general_plugins)
  - [coredns_listen_port](#coredns_listen_port)
  - [coredns_version](#coredns_version)
- [Discovered Tags](#discovered-tags)
- [Dependencies](#dependencies)
- [License](#license)
- [Author](#author)

---

## Requirements

- Minimum Ansible version: `2.13`

## Default Variables

### coredns_arch

Target system architecture of the binary

#### Default value

```YAML
coredns_arch: "{{ {'x86_64': 'amd64', 'aarch64': 'arm64', 'arm64': 'arm64', 'armv5tel': 'arm', 'armv6l': 'arm', 'armv7l': 'arm', 'loongarch64': 'loong64', 'mips': 'mips', 'mips64el': 'mips64le', 'ppc64le': 'ppc64le', 'riscv64': 'riscv64', 's390x': 's390x'}.get(ansible_facts['architecture'], 'amd64') }}"
```

### coredns_default_zones

List of default zone file definitions

#### Default value

```YAML
coredns_default_zones: []
```

#### Example usage

```YAML
coredns_default_zones:
  - name: example.org
    plugins:
      - name: prometheus
      - name: log
      - name: errors
      - name: chaos
        args: CoreDNS-001 info@coredns.io
      - name: dnssec
        config: |
          key file Kexample.org.+013+45330
    content: |
      $ORIGIN example.org.
      @	3600 IN	SOA sns.dns.icann.org. noc.dns.icann.org. (
              2017042745 ; serial
              7200       ; refresh (2 hours)
              3600       ; retry (1 hour)
              1209600    ; expire (2 weeks)
              3600       ; minimum (1 hour)
              )

        3600 IN NS a.iana-servers.net.
        3600 IN NS b.iana-servers.net.

      www     IN A     127.0.0.1
              IN AAAA  ::1
  - name: example.de
    url: http://example.com/example-zone
  - name: example.eu
    src: path/to/template.j2
  - name: example.org
    state: absent
```

### coredns_download

URL to the archive of the release to install

#### Default value

```YAML
coredns_download: https://github.com/coredns/coredns/releases/download/v{{ coredns_version }}/coredns_{{ coredns_version }}_linux_{{ coredns_arch }}.tgz
```

### coredns_extra_zones

List of extra zone file definitions

#### Default value

```YAML
coredns_extra_zones: []
```

#### Example usage

```YAML
coredns_extra_zones:
  - name: example.org
    plugins:
      - name: prometheus
      - name: log
      - name: errors
      - name: chaos
        args: CoreDNS-001 info@coredns.io
      - name: dnssec
        config: |
          key file Kexample.org.+013+45330
    content: |
      $ORIGIN example.org.
      @	3600 IN	SOA sns.dns.icann.org. noc.dns.icann.org. (
              2017042745 ; serial
              7200       ; refresh (2 hours)
              3600       ; retry (1 hour)
              1209600    ; expire (2 weeks)
              3600       ; minimum (1 hour)
              )

        3600 IN NS a.iana-servers.net.
        3600 IN NS b.iana-servers.net.

      www     IN A     127.0.0.1
              IN AAAA  ::1
  - name: example.de
    url: http://example.com/example-zone
  - name: example.eu
    src: path/to/template.j2
  - name: example.org
    state: absent
```

### coredns_general_config

Optional raw config to overwrite the Corefile

#### Default value

```YAML
coredns_general_config:
```

### coredns_general_enabled

Enable the default zone part of core config

#### Default value

```YAML
coredns_general_enabled: true
```

### coredns_general_name

Zone for the general standard configuration

#### Default value

```YAML
coredns_general_name: .
```

### coredns_general_plugins

List of plugins for standard configuration

#### Default value

```YAML
coredns_general_plugins:
  - name: errors
  - name: log
  - name: prometheus
  - name: hosts
  - name: forward
    args: . 8.8.8.8 1.1.1.1
  - name: cache
    args: 30
  - name: loop
  - name: loadbalance
```

#### Example usage

```YAML
coredns_general_plugins:
  - name: errors
  - name: log
  - name: prometheus
  - name: chaos
    args: CoreDNS-001 info@coredns.io
  - name: cache
    args: 30
  - name: loop
  - name: loadbalance
```

### coredns_listen_port

Override the port binding for CoreDNS

#### Default value

```YAML
coredns_listen_port:
```

### coredns_version

Version of the release to install

#### Default value

```YAML
coredns_version: 1.15.0
```

## Discovered Tags

**_coredns_**

## Dependencies

- None

## License

Apache-2.0

## Author

[Thomas Boerger](https://github.com/tboerger)
