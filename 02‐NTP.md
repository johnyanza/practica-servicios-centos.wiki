# Runbook Técnico: Sincronización Horaria Corporativa (Chrony / NTP)

## 01 Arquitectura y Requisitos

### Topología de Red
El servidor CentOS Stream actúa como fuente de tiempo autoritativa (`Stratum 10`) dentro de la red local para sincronizar el reloj del cliente Windows anfitrión mediante el protocolo NTP.

```text
+-----------------------+          Red Bridge (LAN)          +------------------------+

|   Host Windows 10/11  | <================================> |  Servidor CentOS Stream |
|   Servicio: w32time   |         Puerto 123 / UDP (NTP)     |   Demonio: chronyd     |
+-----------------------+                                    +------------------------+
```

### Requisitos Técnicos
* **Demonio NTP:** `chrony` (`chronyd`).
* **Protocolo y Puerto:** UDP `123`.
* **Cliente:** Servicio de Hora de Windows (`w32time`).

---

## 02 Despliegue y Configuración

1. **Instalación de Chrony:**
   ```bash
   sudo dnf install -y chrony
   sudo systemctl enable --now chronyd
   ```
2. **Configuración de `/etc/chrony.conf`:** Se habilita la recepción de consultas de la red local y el modo servidor local de respaldo:
   ```text
   allow 192.168.0.0/16
   local stratum 10
   ```
3. **Reinicio del demonio:**
   ```bash
   sudo systemctl restart chronyd
   ```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Matriz de Puertos y Firewalld

| Servicio | Puerto / Protocolo | Zona Firewalld | Acción |
| :--- | :--- | :--- | :--- |
| `ntp` | `123 / UDP` | `public` | Permitido permanentemente |

Reglas aplicadas:
```bash
sudo firewall-cmd --add-service=ntp --permanent
sudo firewall-cmd --reload
```

### Políticas de SELinux
* **Contexto del proceso:** `system_u:system_r:chronyd_t:s0`
* **Etiqueta de puerto:** `ntp_port_t` (`123/udp`)
* **Archivos de configuración:** `etc_t` (`/etc/chrony.conf`)

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Desconfiguración intencional en Windows:** Se altera manualmente la hora/zona horaria del anfitrión.
2. **Verificación en CentOS:**
   ```bash
   chronyc sources -v
   chronyc clients
   ```
3. **Sincronización forzada en Windows (CMD Administrador):**
   ```cmd
   w32tm /config /manualpeerlist:"<IP_CENTOS>" /syncfromflags:manual /reliable:YES /update
   net stop w32time && net start w32time
   w32tm /resync
   w32tm /query /status
   ```

> 
<img width="1024" height="635" alt="image" src="https://github.com/user-attachments/assets/979d22a6-117d-4721-9a7f-53ba4c9895dd" />
<img width="1024" height="551" alt="image" src="https://github.com/user-attachments/assets/6ea4b776-d0e9-47d0-a61a-b6fe095cc30c" />
<img width="1024" height="559" alt="image" src="https://github.com/user-attachments/assets/eaf2a3e7-134f-4142-a2dd-2655a041f1da" />


### Plan de Contingencia (Troubleshooting)

| Incidente | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| **Fallo de validación de certificados SSL/TLS** | Desfase horario severo entre cliente y servidor. | Forzar sincronización NTP inmediata (`chronyc makestep` en Linux / `w32tm /resync` en Windows). |
| **El equipo no sincroniza (`No valid time data`)** | Puerto `123/UDP` bloqueado por Firewalld o directiva `allow` ausente. | Añadir `allow <subred>` en `/etc/chrony.conf` y abrir servicio `ntp` en `firewalld`. |
| **Servidor NTP marcado como no confiable** | Falta de acceso a Internet hacia servidores Stratum superiores. | Configurar `local stratum 10` en `/etc/chrony.conf` para operar de forma autónoma en LAN. |
