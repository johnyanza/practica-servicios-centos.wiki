# Runbook Técnico: Transferencia Segura de Archivos (FTP - vsftpd)

## 01 Arquitectura y Requisitos

### Topología de Red
El servidor `vsftpd` gestiona transferencias de archivos autenticado bajo el principio de mínimo privilegio, utilizando un usuario enjaulado (`chroot`) sin acceso a terminal interactiva.

```text
+-----------------------+          Red Bridge (LAN)          +------------------------+

|   Host Windows 10/11  | <================================> |  Servidor CentOS Stream |
|  Cliente: MobaXterm   |   Puertos 20, 21 y 40000-40100/TCP |   Demonio: vsftpd      |
+-----------------------+                                    +------------------------+
```

### Requisitos Técnicos
* **Servidor FTP:** `vsftpd`.
* **Cuenta de servicio:** `ftp_estudiante` con shell `/sbin/nologin`.
* **Modo de transferencia:** Pasivo (`PASV`).

---

## 02 Despliegue y Configuración

1. **Instalación del paquete:**
   ```bash
   sudo dnf install -y vsftpd
   sudo systemctl enable --now vsftpd
   ```
2. **Creación del usuario restringido sin shell:**
   ```bash
   sudo useradd -s /sbin/nologin ftp_estudiante
   sudo passwd ftp_estudiante
   echo "/sbin/nologin" | sudo tee -a /etc/shells
   ```
3. **Parámetros clave en `/etc/vsftpd/vsftpd.conf`:**
   ```ini
   anonymous_enable=NO
   local_enable=YES
   write_enable=YES
   chroot_local_user=YES
   allow_writeable_chroot=YES
   pasv_enable=YES
   pasv_min_port=40000
   pasv_max_port=40100
   ```
4. **Reinicio del servicio:**
   ```bash
   sudo systemctl restart vsftpd
   ```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Matriz de Puertos y Firewalld

| Servicio / Rango | Puerto / Protocolo | Función | Zona |
| :--- | :--- | :--- | :--- |
| `ftp` | `21 / TCP` | Canal de control y comandos | `public` |
| `ftp-data` | `20 / TCP` | Canal de datos activo | `public` |
| `pasv-ports` | `40000-40100 / TCP` | Canal de datos pasivo | `public` |

Comandos aplicados:
```bash
sudo firewall-cmd --add-service=ftp --permanent
sudo firewall-cmd --add-port=40000-40100/tcp --permanent
sudo firewall-cmd --reload
```

### Políticas de SELinux y Endurecimiento
* **Booleano SELinux:** Se habilita el acceso de lectura/escritura a directorios personales mediante:
  ```bash
  sudo setsebool -P ftpd_full_access on
  ```
* **Seguridad de cuentas:** El uso de `/sbin/nologin` impide que `ftp_estudiante` ejecute comandos en Bash por SSH.

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Transferencia de archivos:** Subida y descarga de archivos de prueba vía FTP desde MobaXterm usando `ftp_estudiante`.
2. **Prueba negativa de acceso a consola:** Intento de conexión SSH con `ftp_estudiante`, verificando el rechazo inmediato de sesión.

> 
<img width="1024" height="639" alt="image" src="https://github.com/user-attachments/assets/67c876bc-b885-4997-8d03-76aecbd78c50" />
<img width="1024" height="541" alt="image" src="https://github.com/user-attachments/assets/1c87aaef-6a7a-469b-92a6-e89812491cbf" />
<img width="1024" height="644" alt="image" src="https://github.com/user-attachments/assets/6de2a43c-2168-4d78-841a-651f37243dd0" />


### Plan de Contingencia (Troubleshooting)

| Incidente | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| **Bloqueo al subir archivos (`553 Could not create file`)** | Política restrictiva de SELinux sobre directorios locales. | Activar booleano `sudo setsebool -P ftpd_full_access on` o asignar contexto `public_content_rw_t`. |
| **Error `530 Login incorrect` con usuario válido** | PAM rechaza usuarios cuyo shell (`/sbin/nologin`) no figura en `/etc/shells`. | Agregar `/sbin/nologin` al archivo `/etc/shells` y reiniciar `vsftpd`. |
| **Error `500 OOPS: refusing to run with writable root inside chroot()`** | Restricción de seguridad de `vsftpd` cuando el directorio raíz del usuario tiene permisos de escritura. | Añadir la directiva `allow_writeable_chroot=YES` en `/etc/vsftpd/vsftpd.conf`. |
