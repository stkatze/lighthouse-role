lighthouse-role
===============

Install and configure LightHouse — a web UI for ClickHouse — behind Nginx on Ubuntu hosts. The role installs Nginx, downloads and unpacks the LightHouse static files, deploys the Nginx virtual host configuration, and enables the site.

Requirements
------------

- Ansible 2.12 or newer.
- Target hosts running Ubuntu 20.04 or 22.04 (the role uses the `apt`, `systemd`, and `file` modules).
- Outbound internet access to `github.com` to download the LightHouse archive.
- The `nginx` package must be available from the standard Ubuntu repositories (the role installs it itself).

Role Variables
--------------

Variables defined in `defaults/main.yml` (intended to be overridden by the user):

- `lighthouse_version` — LightHouse version (GitHub tag) to install. Default: `"1.0.0"`.
- `lighthouse_install_dir` — Directory where the static files are unpacked. Default: `"/var/www/lighthouse"`.
- `lighthouse_nginx_port` — Port Nginx listens on. Default: `80`.
- `lighthouse_nginx_server_name` — Value of `server_name` in the Nginx config. Default: `"_"`.
- `lighthouse_archive_url` — URL of the LightHouse archive, built from `lighthouse_version`. Default: `"https://github.com/VKCOM/lighthouse/archive/refs/tags/v{{ lighthouse_version }}.tar.gz"`.

Variables defined in `vars/main.yml` (constants, not meant to be overridden):

- `lighthouse_archive_path` — Temporary path where the downloaded archive is stored.
- `lighthouse_nginx_conf` — Path to the Nginx virtual host configuration file.

Variables read from the global scope: the role does not read `hostvars` or group vars directly, but `lighthouse_nginx_server_name` may be set via group vars or host vars when a specific domain is required.

Dependencies
------------

None. The role has no Galaxy dependencies (`meta/main.yml` declares `dependencies: []`). Nginx is installed inside the role because it is a mandatory prerequisite for serving LightHouse.

Example Playbook
----------------

    - hosts: lighthouse
      become: true
      roles:
         - { role: lighthouse, lighthouse_nginx_port: 8080, lighthouse_nginx_server_name: "lighthouse.example.com" }

License
-------

MIT
