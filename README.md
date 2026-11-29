# Ansible Role: Sendspin

Install and configure the [Sendspin C++ client](https://github.com/Sendspin/sendspin-cpp-cli)
as a systemd service for synchronised audio playback.

## Requirements

- Raspberry Pi OS Trixie using systemd and 64-bit ARM userland (`arm64`).
- Ansible fact gathering enabled.
- Root privileges, typically through `become: true`.
- An audio output device configured on the target host.

The role uses only `ansible.builtin` modules; no additional collections are required.

Support is currently limited to the tested platform: 64-bit Raspberry Pi OS
Trixie. Other Debian Trixie ARM64 systems may work but have not been tested.
The role checks OS compatibility and userland architecture, not Raspberry Pi
hardware identity. Galaxy metadata lists Debian `trixie` as the underlying platform.

To check the userland architecture on the target host:

```sh
dpkg --print-architecture
```

The result must be `arm64`. A 64-bit kernel with 32-bit (`armhf`) userland is not
supported, even if `uname -m` reports `aarch64`.

## Role Variables

Public configuration is defined in [`defaults/main.yml`](defaults/main.yml).
Override these variables in your inventory, group vars, host vars or playbook.

| Variable | Default | Description |
| --- | --- | --- |
| `sendspin_version` | `"1.0.1"` | Release version to install, without the leading `v`. |
| `sendspin_player_name` | `"{{ inventory_hostname_short \| replace('-', ' ') }}"` | Friendly player name. Spaces are supported. By default, dashes in the short inventory hostname become spaces. |
| `sendspin_audio_device` | `""` | Audio output device written to the client's `output` setting. Must be set to a non-empty string. |
| `sendspin_alsa_mixer` | `""` | Optional ALSA hardware mixer in `<card>:<control>` format. Empty leaves software volume control enabled. |
| `sendspin_alsa_mixer_curve` | `"spec"` | Hardware mixer volume curve: `spec` or `cubic`. Only written when `sendspin_alsa_mixer` is set. |

The player name is derived from the **inventory hostname**, not the target host's
system hostname. For example, `living-room.example.com` becomes `living room`.
An explicitly supplied name is used unchanged.


## Example Playbook

With this repository available as `ansible-role-sendspin` in your Ansible roles
path:

```yaml
---
- name: Configure Sendspin players
  hosts: players
  become: true
  gather_facts: true
  roles:
    - role: ansible-role-sendspin
```

Example inventory:

```ini
[players]
living-room ansible_host=192.168.1.50
```

Set the audio output device in `host_vars/living-room.yml`, using a device value
supported by the C++ client on that host:

```yaml
---
sendspin_player_name: "Living Room"
sendspin_audio_device: "alsa:hw:CARD=sndrpihifiberry,DEV=0"
sendspin_alsa_mixer: "sndrpihifiberry:Digital"
sendspin_alsa_mixer_curve: "cubic"
```

This example uses the tested HiFiBerry output. Choose the appropriate device for
your hardware; run `sendspin-cli -l` on the target host to list available devices.
See the [upstream documentation](https://github.com/Sendspin/sendspin-cpp-cli)
for supported audio outputs and device configuration.

With an ALSA output, `sendspin_alsa_mixer` directs volume and mute changes to the
hardware mixer instead of applying software gain. If the mixer cannot be opened
or set, Sendspin falls back to software gain. The `cubic` curve makes the volume
mapping track alsamixer's slider; `spec` uses Sendspin's default perceived-loudness
curve. See [upstream configuration](https://github.com/Sendspin/sendspin-cpp-cli/wiki/Configuration#every-key)
for details.

## Managed Resources

The role:

- Installs `ca-certificates` and `xz-utils` through APT.
- Downloads the selected release's `.deb` into `/var/cache/apt/archives/`.
- Verifies the download against the release's `SHA256SUMS` file.
- Installs the package through APT.
- Writes the player name, audio output and optional ALSA mixer settings to `/etc/sendspin-cli.conf`.
- Enables and starts `sendspin-cli.service`.
- Restarts the service when the package or configuration changes.

To select another release, change `sendspin_version` and rerun the playbook. That
release must provide a matching Linux `.deb` and `SHA256SUMS` file using the
upstream naming scheme.

## Pairing

After installation, pair the player with your Sendspin server using the
[upstream pairing instructions](https://github.com/Sendspin/sendspin-cpp-cli/wiki/Pairing-a-Player).
Pairing is required by default and is not managed by this role.

## Troubleshooting

Inspect the service and its logs on the target host:

```sh
systemctl status sendspin-cli.service
journalctl -u sendspin-cli.service -f
```

Host validation fails if the host is not a Debian-family Trixie system using
systemd, its userland package architecture is not `arm64`, or
`sendspin_audio_device` is empty.

## Development

GitHub Actions runs Ansible linting and syntax checks on pushes and pull requests.
To run the same checks locally:

```sh
python -m pip install ansible-core 'ansible-lint>=26,<27'
ansible-lint
ansible-playbook --syntax-check -i localhost, tests/syntax.yml
```

These are static checks; they do not install Sendspin or test audio playback.
