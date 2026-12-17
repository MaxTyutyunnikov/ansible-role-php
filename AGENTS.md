# AGENTS.md

## What this is

Vendored fork of [`geerlingguy/ansible-role-php`](https://github.com/geerlingguy/ansible-role-php), mounted as the git submodule `roles/MaxTyutyunnikov.php` in CinemaBox-DevOps. It is an Ansible role, not a PHP app — the `.php` suffix is only the role directory name. The role itself is named `php` (`meta/main.yml`), and inherited docs/CI still say `geerlingguy.php`.

`.git` is a gitdir pointer to `../../.git/modules/roles/MaxTyutyunnikov.php`; git commands fail from this directory alone. Run git from the superproject.

## Commands

```bash
yamllint .                 # the only lint CI runs (line length 120 is warning-level)
ansible-lint               # optional; .ansible-lint skips yaml, risky-shell-pipe, no-handler, role-name

pip3 install ansible molecule molecule-plugins[docker] docker
MOLECULE_DISTRO=debian12 molecule test    # or: molecule converge
```

- Molecule uses the Docker driver with privileged containers and host cgroupns. `MOLECULE_DISTRO` selects `geerlingguy/docker-<distro>-ansible`. Default is `rockylinux9`; CI matrix is debian11/12/13 + ubuntu2204/2404 (Rocky 9 is disabled upstream, issue #434).
- CI pins Python 3.13; don't bump to 3.14+ until the Ansible version supports it.
- `converge.yml` references the role as `geerlingguy.php`, and CI checks the repo out under that name. A checkout named `MaxTyutyunnikov.php` needs a `geerlingguy.php` symlink for Molecule role resolution; `role_name_check: 1` is enabled.
- Molecule requirements pull `geerlingguy.repo-remi` and `geerlingguy.git`; the RedHat branch of `converge.yml` needs repo-remi.

## How the role is wired

`tasks/main.yml` is the entrypoint:

1. load `vars/{{ ansible_facts.os_family }}.yml`, then `vars/{{ distribution }}-{{ major_version }}.yml` if present;
2. copy internal `__php_*` values into public `php_*` facts only when the user has not set them;
3. run `setup-RedHat.yml` / `setup-Debian.yml`, or `install-from-source.yml` when `php_install_from_source`;
4. run `configure.yml` → `configure-apcu.yml` → `configure-opcache.yml` → `configure-fpm.yml`.

- `defaults/main.yml` is the public `php_*` interface; `vars/*.yml` hold internal `__php_*` platform values. Renaming a `__php_*` var requires updating the matching `set_fact` in `tasks/main.yml`.
- Adding a distro: create `vars/<Distro>-<major>.yml` with `__php_default_version_debian` (Debian family) and, if needed, a full `__php_packages` list. Version defaults live in `vars/Debian.yml` (8.2), `Ubuntu-20/22/24.yml` (7.4/8.1/8.3), `Debian-11/12/13.yml` (7.4/8.2/8.4).
- `php_packages` is derived from `__php_packages` only when undefined; defining it replaces the OS defaults. `php_packages_extra` is additive.
- OPcache is built statically into PHP 8.5+ (no `opcache.so`); set `php_opcache_zend_extension: ""` to omit `zend_extension` in `10-opcache.ini` (the template skips the line when empty).
- Handlers chain: `restart webserver` → notifies `restart php-fpm`. Both no-op when `php_enable_webserver` / `php_enable_php_fpm` are false, and both skip check mode. Config-file tasks notify `restart webserver`.
- `configure-fpm.yml` skips managing the FPM service when `ansible_facts.distribution == "Debian"` (the package starts it); Ubuntu is still managed. On systemd hosts it uses the `systemd` module, otherwise `service`.
- Source install (`install-from-source.yml`) is gated on `'--enable-fpm' in php_source_configure_command`: on systemd hosts it templates `/etc/systemd/system/{{ php_fpm_daemon }}.service` from `php-fpm.service.j2` and reloads systemd only when the unit changed; on non-systemd hosts it falls back to the SysV script from `fpm-init.j2`. `fpm-init.j2` must advertise only `# Provides: {{ php_fpm_daemon }}` — a generic `php-fpm` breaks `insserv` when multiple scripts exist.
- The source-install path is legacy and untested in CI (the source-install scenario is commented out). Its default configure flags (`--with-mcrypt`, `--enable-gd-native-ttf`, …) are invalid on modern PHP, and it uses `php_default_version_debian`, which is only set on Debian. Treat it as broken unless verified.

## Conventions

- YAML: 2-space indent, `---` document start, one `name:` per task. Newer files use FQCN (`ansible.builtin.*`); older ones use short names — match the file you edit.
- Update `README.md` when adding or renaming a `php_*` variable; it is the only variable reference.
- CI workflows are inherited from upstream and hardcode `geerlingguy.php` plus Galaxy release; don't rewrite them unless the task is fork maintenance.
- No unit tests. Verification is `yamllint .` plus a Molecule run on a supported distro.
