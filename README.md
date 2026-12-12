# Playbooks de Ansible para configurar servidores Linux

[![Ansible Lint](https://github.com/ygallardops/ansible-playbooks/actions/workflows/lint.yml/badge.svg)](https://github.com/ygallardops/ansible-playbooks/actions/workflows/lint.yml)
[![Licencia MIT](.github/badges/licencia-mit.svg)](LICENSE)

> **Laboratorio personal de aprendizaje.** Playbooks de práctica que escribo para entender Ansible a fondo. Pasan `ansible-lint` en CI, pero no los mantengo como un producto.

Cuatro roles para preparar un servidor Linux: paquetes base, refuerzo de seguridad (hardening) básico y Docker. Cada rol detecta el sistema operativo y carga sus variables específicas.

## Qué hace cada rol

| Rol | Qué hace | Sistemas con variables propias |
| --- | --- | --- |
| `bootstrap` | Instala Python en Alpine, que no lo trae, y recién entonces recoge los datos del servidor (facts). | Alpine |
| `common` | Instala paquetes base, fija la zona horaria en UTC y, si se pide, actualiza el sistema. | Debian, Red Hat, Amazon Linux, Arch Linux, SUSE y Alpine |
| `security` | Firewall (`ufw` o `firewalld`), SSH sin acceso root ni contraseña, y Fail2Ban (en Red Hat, desde EPEL). | Solo las familias Debian y Red Hat |
| `docker` | Instala Docker y el plugin Compose desde los repositorios oficiales y configura la rotación de logs en `daemon.json`. | Debian, Ubuntu, Red Hat, Amazon Linux, Arch Linux, SUSE y Alpine |

> [!NOTE]
> `common` y `docker` se detienen al inicio con un mensaje claro si el sistema no es de una familia soportada. `security` no tiene variables para Arch Linux, SUSE ni Alpine, así que en esos sistemas falla al cargarlas; si los usas, quita ese rol de `site.yml`.

Otros detalles:

- El primer play corre con `gather_facts: false`: recoger facts necesita Python en el servidor, así que `bootstrap` lo instala primero (solo si falta y solo donde existe `apk`) y después ejecuta `setup`.
- El puerto de `security_ssh_port` siempre se abre en el firewall, aunque no esté en `security_allowed_ports`, para no perder el acceso al cambiarlo.
- En RHEL, Rocky y Alma, `common` activa EPEL, de donde vienen `htop` y Fail2Ban. Por eso `security` necesita que `common` se ejecute antes, como en `site.yml`.
- En la familia Red Hat no se pide `curl`: EL9 trae `curl` o `curl-minimal`, y pedir uno cuando está el otro choca.
- Amazon Linux 2023 no es compatible con EPEL: ahí usa `security_enable_fail2ban: false`.
- En sistemas con SELinux activo, cambiar `security_ssh_port` también requiere etiquetar el puerto (`semanage port -a -t ssh_port_t -p tcp <puerto>`). El rol no lo hace.

- En Debian y Ubuntu, el repositorio de Docker se firma con un archivo de claves en `/etc/apt/keyrings`, sin el obsoleto `apt-key`, y toma la arquitectura del servidor (`amd64` o `arm64`).
- Los roles están pensados para ser idempotentes: ejecutarlos otra vez no debería cambiar nada si el servidor ya está en el estado esperado.

## Estructura

Cada rol separa la lógica (`tasks`), los datos internos por sistema operativo (`vars`) y lo que puedes sobrescribir (`defaults`).

```text
.
├── ansible.cfg              # Configuración global
├── inventory.ini            # Inventario de servidores
├── site.yml                 # Playbook principal
├── collections/
│   └── requirements.yml     # community.general y ansible.posix
├── roles/
│   ├── bootstrap/           # Python en Alpine
│   ├── common/              # Paquetes base y zona horaria
│   ├── security/            # Firewall, SSH y Fail2Ban
│   └── docker/              # Docker y Compose
└── .github/workflows/
    ├── lint.yml             # ansible-lint en CI
    └── test.yml             # Roles aplicados a contenedores en CI
```

## Uso

1. Clona el repositorio:

   ```bash
   git clone https://github.com/ygallardops/ansible-playbooks.git
   cd ansible-playbooks
   ```

2. Instala las colecciones:

   ```bash
   ansible-galaxy install -r collections/requirements.yml
   ```

3. Edita `inventory.ini` con las direcciones de tus servidores:

   ```ini
   [servers]
   192.168.1.10 ansible_user=ubuntu
   192.168.1.11 ansible_user=root  # Ejemplo para Alpine
   ```

4. Ejecuta el playbook:

   ```bash
   ansible-playbook -i inventory.ini site.yml
   ```

## Variables

| Variable | Descripción | Valor por defecto |
| --- | --- | --- |
| `common_upgrade_system` | Si es `true`, actualiza todos los paquetes del sistema. | `false` |
| `docker_users` | Usuarios que se agregan al grupo `docker`. | El usuario de la conexión |
| `docker_daemon_options` | Contenido de `/etc/docker/daemon.json`. | `overlay2` y logs `json-file` con rotación |

### Rol `security`

| Variable | Descripción | Valor por defecto |
| --- | --- | --- |
| `security_ssh_port` | Puerto de SSH; se abre en el firewall. | `22` |
| `security_ssh_permit_root_login` | Permite el acceso root por SSH (`yes` o `no`). | `"no"` |
| `security_ssh_password_authentication` | Permite iniciar sesión por SSH con contraseña. | `"no"` |
| `security_enable_firewall` | Activa la gestión del firewall. | `true` |
| `security_allowed_ports` | Puertos TCP que se abren, además del de SSH. | `[22, 80, 443]` |
| `security_enable_fail2ban` | Instala y activa Fail2Ban. | `true` |

## CI

Cada push y pull request hacia `main` ejecuta `ansible-lint` con GitHub Actions ([`lint.yml`](.github/workflows/lint.yml)).

Además, cada push ejecuta [`test.yml`](.github/workflows/test.yml), que aplica los roles a contenedores de Alpine 3.20, Debian 12 y Rocky Linux 9 y comprueba que queden instalados Python, los paquetes base y, en Debian y Rocky, Fail2Ban. Los contenedores no arrancan systemd ni OpenRC, así que esa prueba no cubre las tareas que gestionan servicios (firewall, SSH, cron, Docker) ni el rol `docker`.

## Autor

Yerson Gallardo. Más proyectos y casos de estudio en [yersongallardo.com](https://yersongallardo.com/).

## Licencia

[MIT](LICENSE)
