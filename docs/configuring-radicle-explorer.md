<!--
SPDX-FileCopyrightText: 2020 - 2024 MDAD project contributors
SPDX-FileCopyrightText: 2020 - 2024 Slavi Pantaleev
SPDX-FileCopyrightText: 2020 Aaron Raimist
SPDX-FileCopyrightText: 2020 Chris van Dijk
SPDX-FileCopyrightText: 2020 Dominik Zajac
SPDX-FileCopyrightText: 2020 Mickaël Cornière
SPDX-FileCopyrightText: 2022 François Darveau
SPDX-FileCopyrightText: 2022 Julian Foad
SPDX-FileCopyrightText: 2022 Warren Bailey
SPDX-FileCopyrightText: 2023 Antonis Christofides
SPDX-FileCopyrightText: 2023 Felix Stupp
SPDX-FileCopyrightText: 2023 Pierre 'McFly' Marty
SPDX-FileCopyrightText: 2024 - 2025 Suguru Hirahara

SPDX-License-Identifier: AGPL-3.0-or-later
-->

# Setting up Radicle Explorer

This is an [Ansible](https://www.ansible.com/) role which installs [Radicle Explorer](https://app.radicle.xyz/nodes/seed.radicle.xyz/rad%3Az4V1sjrXqjvFdnCUbxPFqd5p4DtH5) to run as a [Docker](https://www.docker.com/) container wrapped in a systemd service.

Radicle Explorer allows you to interact with [Radicle](https://radicle.xyz/), a peer-to-peer code collaboration and publishing stack, directly from your web browser. The role is configured to use [`serve`](https://www.npmjs.com/package/serve) to serve it as a single page application, as the package is simple and stable, and does not require any additional privileges either.

See the project's [documentation](https://app.radicle.xyz/nodes/seed.radicle.xyz/rad%3Az4V1sjrXqjvFdnCUbxPFqd5p4DtH5/tree/README.md) to learn what Radicle Explorer does and why it might be useful to you.

## Adjusting the playbook configuration

To enable Radicle Explorer with this role, add the following configuration to your `vars.yml` file.

**Note**: the path should be something like `inventory/host_vars/mash.example.com/vars.yml` if you use the [MASH Ansible playbook](https://github.com/mother-of-all-self-hosting/mash-playbook).

```yaml
########################################################################
#                                                                      #
# radicle_explorer                                                     #
#                                                                      #
########################################################################

radicle_explorer_enabled: true

########################################################################
#                                                                      #
# /radicle_explorer                                                    #
#                                                                      #
########################################################################
```

### Set the hostname

To enable Radicle Explorer you need to set the hostname as well. To do so, add the following configuration to your `vars.yml` file. Make sure to replace `example.com` with your own value.

```yaml
radicle_explorer_hostname: "example.com"
```

After adjusting the hostname, make sure to adjust your DNS records to point the domain to your server.

**Note**: hosting Radicle Explorer under a subpath (by configuring the `radicle_explorer_path_prefix` variable) does not seem to be possible due to Radicle Explorer's technical limitations.

### Replacing static resources (optional)

It is possible to replace static resources served from the [`public/`](https://app.radicle.xyz/nodes/seed.radicle.xyz/rad%3Az4V1sjrXqjvFdnCUbxPFqd5p4DtH5/tree/public/) directory by adding yours to the `templates/public` directory. For example, running the installation command after adding `images/default-seed-header.png` inside the directory will have [this default header image](https://app.radicle.xyz/nodes/seed.radicle.xyz/rad:z4V1sjrXqjvFdnCUbxPFqd5p4DtH5/tree/public/images/default-seed-header.png) replaced with your own header image.

### Extending the configuration

There are some additional things you may wish to configure about the component.

Take a look at:

- [`defaults/main.yml`](../defaults/main.yml) for some variables that you can customize via your `vars.yml` file.

See [`default.json`](https://app.radicle.xyz/nodes/seed.radicle.xyz/rad:z4V1sjrXqjvFdnCUbxPFqd5p4DtH5/tree/config/default.json) for a complete list of the server's config options.

## Installing

After configuring the playbook, run the installation command of your playbook as below:

```sh
ansible-playbook -i inventory/hosts setup.yml --tags=setup-all,start
```

If you use the MASH playbook, the shortcut commands with the [`just` program](https://github.com/mother-of-all-self-hosting/mash-playbook/blob/main/docs/just.md) are also available: `just install-all` or `just setup-all`

## Usage

After running the command for installation, Radicle Explorer becomes available at the specified hostname like `https://example.com`.

To browse a repository on the seed node available at `seed.example.com`, open the URL `https://example.com/nodes/seed.example.com`.

For example, the Radicle Explorer's repository (`rad:z4V1sjrXqjvFdnCUbxPFqd5p4DtH5`) seeded from `seed.radicle.xyz` can be browsed on your Radicle Explorer at `https://example.com` from the URL `https://example.com/nodes/seed.radicle.xyz/rad%3Az4V1sjrXqjvFdnCUbxPFqd5p4DtH5`.

## Troubleshooting

### Check the service's logs

You can find the logs in [systemd-journald](https://www.freedesktop.org/software/systemd/man/systemd-journald.service.html) by logging in to the server with SSH and running `journalctl -fu radicle-explorer` (or how you/your playbook named the service, e.g. `mash-radicle-explorer`).
