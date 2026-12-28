# 🤖 Ansible Playbooks — IaC Multi-OS

Colección de playbooks de **Ansible** orientados a Infraestructura como Código (IaC): instalación de servicios, auditoría de servidores, actualización masiva y relevamiento de hardware/software.

> 📌 Repositorio de uso real y laboratorio — playbooks probados en entornos híbridos Linux (Debian/Ubuntu y RHEL/CentOS).

---

## 📂 Playbooks incluidos

| Playbook | Descripción | OS objetivo |
|---|---|---|
| [`apacheinstalacion.yml`](https://github.com/guimore/ansible-playbooks/blob/main/apacheinstalacion.yml) | Instalación de Apache con lógica condicional según `ansible_os_family` (apt en Debian/Ubuntu, dnf en RHEL/CentOS) | Multi-OS |
| [`info.yml`](https://github.com/guimore/ansible-playbooks/blob/main/info.yml) | Auditoría en tiempo real: hostname, IP, interfaces de red y puntos de montaje de todos los servidores del inventario | Linux |
| [`actualiza_and_reinicia.yaml`](https://github.com/guimore/ansible-playbooks/blob/main/actualiza_and_reinicia.yaml) | Actualización de paquetes y reinicio controlado de servidores | Linux |
| [`relevamiento.yaml`](https://github.com/guimore/ansible-playbooks/blob/main/relevamiento.yaml) | Relevamiento de sistema operativo, hardware y software instalado | Linux |

---

## 🛠️ Stack

![Ansible](https://img.shields.io/badge/Ansible-EE0000?style=flat&logo=ansible&logoColor=white)
![Red Hat](https://img.shields.io/badge/Red_Hat-EE0000?style=flat&logo=red-hat&logoColor=white)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![YAML](https://img.shields.io/badge/YAML-CB171E?style=flat&logo=yaml&logoColor=white)

---

## ⚙️ Requisitos

- Ansible instalado en el nodo de control (`ansible-core` o el paquete `ansible`)
- Acceso SSH sin contraseña a los nodos gestionados (o configuración de `ansible.cfg`)
- Inventario definido en `/etc/ansible/hosts` o en un archivo `inventory.ini` propio
- Permisos de `sudo`/`become` en los hosts remotos para tareas de instalación y actualización

---

## 🚀 Cómo usarlo

```bash
# 1. Clonar el repo
git clone https://github.com/guimore/ansible-playbooks.git
cd ansible-playbooks

# 2. Verificar conectividad con el inventario
ansible all -i inventory.ini -m ping

# 3. Ejecutar un playbook
ansible-playbook -i inventory.ini apacheinstalacion.yml
ansible-playbook -i inventory.ini info.yml
ansible-playbook -i inventory.ini actualiza_and_reinicia.yaml --ask-become-pass
ansible-playbook -i inventory.ini relevamiento.yaml
