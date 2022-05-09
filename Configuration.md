## Description

Configuration file: `/etc/gpservice/gp.conf`.

Each section is a VPN gateway address, and `[*]` is a special section that defines the default configuration.

## Example

```ini
[*]
openconnect-args=<value>

[vpn1.company.com]
openconnect-args=--script=/path/to/vpnc-script
```

## Options

### `openconnect-args`

Extra parameters that passed to the `openconnect` command.