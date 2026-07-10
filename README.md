# ansible-obsidian

Rol de Ansible para instalar Obsidian en Linux y macOS.

## Uso

Ejecuta el playbook con `become: true` usando el rol local en la raíz del repositorio:

```yaml
- hosts: all
  become: true
  roles:
    - role: .
      name: obsidian
```

O con el playbook de ejemplo:

```bash
ansible-playbook playbooks/install-obsidian.yml
```

## Soportado

- Linux (Ubuntu/Debian/RHEL/Fedora/CentOS via paquete .deb/.rpm o AppImage)
- macOS (Homebrew)

## Estructura del rol

- `tasks/` contiene la lógica de instalación para cada plataforma.
- `defaults/main.yml` define los valores predeterminados.
- `meta/main.yml` describe la compatibilidad del rol.
- `tests/` incluye archivos para pruebas locales.

## Variables principales

- `ansible_role_package_name_debian`: nombre de paquete para Debian/Ubuntu.
- `ansible_role_package_name_redhat`: nombre de paquete para RedHat/Fedora.
- `ansible_role_package_name_macos`: nombre del paquete Homebrew en macOS.
- `ansible_role_version`: versión de Obsidian a instalar.
- `obsidian_release_api_url`: URL para consultar la última versión de Obsidian.
- `obsidian_install_dir`: carpeta donde se instala AppImage en Linux.
- `obsidian_bin_symlink`: enlace simbólico a `/usr/local/bin/obsidian` para AppImage.
- `obsidian_homebrew_package`: paquete Homebrew para macOS.

## Pruebas

```bash
ansible-playbook -i tests/inventory tests/test.yml
```
