# NetBox QR Code

This [NetBox](http://netboxlabs.com/oss/netbox/) plugin generates printable QR code labels for objects in NetBox. Labels are rendered directly on an object's detail view, and each object type can carry several independent label designs — different sizes, different content, or different layouts for the same device.

Supported object types are Device, Module, Rack, Cable, Location, Power Feed, and Power Panel, plus Asset when [netbox-inventory](https://github.com/ArnesSI/netbox-inventory) is installed.

See the [compatibility matrix](COMPATIBILITY.md) for supported NetBox versions.

[![Downloads](https://static.pepy.tech/badge/netbox-qrcode)](https://pepy.tech/project/netbox-qrcode)
[![Downloads](https://static.pepy.tech/badge/netbox-qrcode/month)](https://pepy.tech/project/netbox-qrcode)
[![Downloads](https://static.pepy.tech/badge/netbox-qrcode/week)](https://pepy.tech/project/netbox-qrcode)

![Device QR Code](docs/img/qrcode.png)

## Installation

Brief installation instructions are provided below. For a complete installation guide, please refer to the included [documentation](docs/installation.md).

1. Activate the NetBox virtual environment:

```
$ source /opt/netbox/venv/bin/activate
```

2. Install the plugin from [PyPI](https://pypi.org/project/netbox-qrcode/):

```
$ pip install netbox-qrcode
```

3. Add `netbox_qrcode` to `PLUGINS` in `configuration.py`:

```python
PLUGINS = [
    # ...
    'netbox_qrcode',
]
```

4. Add `netbox-qrcode` to `local_requirements.txt` so the plugin survives future upgrades, then restart NetBox:

```
$ sudo systemctl restart netbox netbox-rq
```

This plugin requires no database migrations.

### Content Security Policy (NetBox 4.8+)

NetBox 4.8 adds the [`SECURE_CSP`](https://netboxlabs.com/docs/netbox/configuration/security/#secure_csp) and `SECURE_CSP_REPORT_ONLY` configuration parameters. Both default to empty, so no policy is sent and the plugin works without any changes.

If you enable a policy, be aware that the label panel relies on:

* inline `<script>` and `<style>` blocks, and an inline `onclick` handler on the print button
* QR codes embedded as `data:image/png;base64,...` images

A policy that forbids these will leave the QR code missing and/or the print button inoperative. Allow them for the relevant directives, for example:

```python
from django.utils.csp import CSP

SECURE_CSP = {
    'default-src': [CSP.SELF],
    'script-src': [CSP.SELF, CSP.UNSAFE_INLINE],
    'style-src': [CSP.SELF, CSP.UNSAFE_INLINE],
    'img-src': [CSP.SELF, 'data:'],
}
```

Do not add `CSP.NONCE` to `script-src` or `style-src` while using this plugin: when a nonce is present browsers ignore `'unsafe-inline'`, and the plugin's inline code carries no nonce, so it would be blocked. Trying the policy first with `SECURE_CSP_REPORT_ONLY` shows any violations without blocking anything.

## Documentation

* [Introduction](docs/index.md) — what the plugin does and how labels are assembled
* [Installation](docs/installation.md) — full installation guide
* [Configuration](docs/configuration.md) — reference for every configuration parameter
* [Label Examples](docs/label-examples.md) — worked label designs you can copy
* [Printing](docs/printing.md) — printer and browser settings for accurate output
* [Change Log](CHANGELOG.md)

## Contributing

Issues and pull requests are welcomed. Please note that pull requests are accepted only for approved issues.

This repository follows the same two-branch model as NetBox itself:

* `feature` — active development of future releases. **Base your pull requests on this branch.**
* `main` — the released code. Releases are cut from here; `feature` is merged into `main` to release.

GitHub defaults the base branch to `main`, so remember to switch the base to `feature` when opening a pull request.
