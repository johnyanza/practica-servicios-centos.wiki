# Runbook Técnico: Servicio de Administración Remota (SSH)
## 01 Arquitectura y Requisitos
### Topología de Red
El entorno opera bajo virtualización Oracle VM VirtualBox con adaptador en **Modo Puente (Bridge)**, permitiendo comunicación bidireccional directa en la misma subred LAN entre el equipo anfitrión (Windows) y el servidor (CentOS Stream).

```text
+-----------------------+          Red Bridge (LAN)          +------------------------+

|   Host Windows 10/11  | <================================> |  Servidor CentOS Stream |
|  Cliente: MobaXterm   |         Puerto 22 / TCP (SSH)      |   Demonio: sshd        |
+-----------------------+                                    +------------------------+
```

### Requisitos Técnicos
* **Sistema Operativo:** CentOS Stream (VM en VirtualBox).
* **Cliente Remoto:** MobaXterm (Windows).
* **Servicio:** OpenSSH Server (`openssh-server`).

---

## 02 Despliegue y Configuración

1. **Verificación e inicio del servicio:**
   ```bash
   sudo dnf install -y openssh-server
   sudo systemctl enable --now sshd
   ```
2. **Validación de interfaz de red:**
   ```bash
   ip -4 addr show
   ```
3. **Conexión desde MobaXterm:** Se configura una nueva sesión SSH apuntando a la dirección IP asignada por DHCP al adaptador Bridge del servidor en el puerto `22`.

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Matriz de Puertos y Firewalld

| Servicio | Puerto / Protocolo | Zona Firewalld | Estado |
| :--- | :--- | :--- | :--- |
| `ssh` | `22 / TCP` | `public` | Habilitado (Por defecto) |

Comandos de verificación:
```bash
sudo firewall-cmd --zone=public --list-services
```

### Políticas de SELinux
* **Contexto del proceso:** `system_u:system_r:sshd_t:s0-s0:c0.c1023`
* **Etiqueta de puerto:** `ssh_port_t` (`22/tcp`)
* **Endurecimiento:** Se restringe el acceso a cuentas de servicio mediante `/sbin/nologin` para evitar escalada de privilegios desde servicios como FTP.

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Verificación del socket activo:**
   ```bash
   sudo ss -tulpn | grep :22
   ```
2. **Inicio de sesión remoto:** Conexión exitosa desde MobaXterm con credenciales administrativas.

>
<img width="1024" height="541" alt="image" src="https://github.com/user-attachments/assets/8b00f5a8-d2e4-40df-9fc5-b9020a20e7e0" />


### Plan de Contingencia (Troubleshooting)

| Incidente | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| **Connection Timed Out** | Cambio de IP por DHCP en red Bridge o adaptador en modo NAT. | Verificar modo Bridge en VirtualBox y consultar nueva IP con `ip a`. |
| **Connection Refused** | El demonio `sshd` está detenido o el puerto 22 bloqueado. | Ejecutar `sudo systemctl restart sshd` y `sudo firewall-cmd --add-service=ssh --permanent`. |
| **Permission Denied (publickey/password)** | Usuario con shell `/sbin/nologin` o contraseña incorrecta. | Validar usuario en `/etc/passwd` y probar con cuenta administrativa habilitada. |
