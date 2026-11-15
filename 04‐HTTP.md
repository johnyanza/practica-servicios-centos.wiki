# Runbook Técnico: Servidor Web Corporativo (HTTP - Apache)

## 01 Arquitectura y Requisitos

### Topología de Red
El servidor web Apache (`httpd`) publica contenido estático personalizado hacia la red local mediante el protocolo HTTP en el puerto `80/TCP`.

```text
+-----------------------+          Red Bridge (LAN)          +------------------------+

|   Host Windows 10/11  | <================================> |  Servidor CentOS Stream |
|  Navegador Web / curl |         Puerto 80 / TCP (HTTP)     |   Demonio: httpd       |
+-----------------------+                                    +------------------------+
```

### Requisitos Técnicos
* **Servidor Web:** Apache HTTP Server (`httpd`).
* **Directorio Raíz (`DocumentRoot`):** `/var/www/html/`.
* **Contenido:** Archivo `index.html` personalizado con nombres completos del estudiante e imagen local.

---

## 02 Despliegue y Configuración

1. **Instalación e inicio de Apache:**
   ```bash
   sudo dnf install -y httpd
   sudo systemctl enable --now httpd
   ```
2. **Despliegue de contenido personalizado en `/var/www/html/index.html`:**
   ```html
   <!DOCTYPE html>
   <html lang="es">
   <head>
     <meta charset="UTF-8">
     <title>Servidor Web - Sistemas Operativos I</title>
   </head>
   <body>
     <h1>Servidor Web Corporativo - CentOS Stream</h1>
     <h2>Estudiante: [TU NOMBRE Y APELLIDO]</h2>
     <img src="evidencia.jpg" alt="Evidencia de laboratorio" width="400">
   </body>
   </html>
   ```
3. **Asignación de permisos de lectura:**
   ```bash
   sudo chmod 644 /var/www/html/index.html /var/www/html/evidencia.jpg
   ```

---

## 03 Aseguramiento Seguridad SELinux/Firewall

### Matriz de Puertos y Firewalld

| Servicio | Puerto / Protocolo | Zona Firewalld | Estado |
| :--- | :--- | :--- | :--- |
| `http` | `80 / TCP` | `public` | Habilitado |
| `https` | `443 / TCP` | `public` | Reservado para TLS |

Reglas aplicadas:
```bash
sudo firewall-cmd --add-service=http --permanent
sudo firewall-cmd --reload
```

### Políticas de SELinux
* **Contexto de proceso:** `httpd_t`
* **Contexto de archivos web:** `httpd_sys_content_t`
* **Restauración de etiquetas:** Se garantiza que todos los recursos multimedia y HTML hereden el contexto correcto para evitar bloqueos de lectura:
  ```bash
  sudo restorecon -Rv /var/www/html/
  ls -Z /var/www/html/
  ```

---

## 04 Pruebas de Aceptación y Troubleshooting

### Casos de Prueba (QA)
1. **Validación de cabeceras y código de estado HTTP:**
   ```bash
   curl -I http://localhost
   ```
   *Resultado esperado:* `HTTP/1.1 200 OK`
2. **Validación visual desde cliente externo:** Acceso desde navegador en Windows a `http://<IP_CENTOS>` visualizando los datos del estudiante y la imagen.

> 
<img width="1024" height="390" alt="image" src="https://github.com/user-attachments/assets/feb54fbe-fa14-4bf9-8356-689aca2102ac" />


### Plan de Contingencia (Troubleshooting)

| Incidente | Causa Raíz | Solución Documentada |
| :--- | :--- | :--- |
| **Error `403 Forbidden` al cargar imagen o página** | Archivo movido desde `/home` conservando contexto SELinux `user_home_t` o permisos restrictivos (`600`). | Ejecutar `sudo chmod 644 /var/www/html/*` y `sudo restorecon -Rv /var/www/html/`. |
| **Sitio inaccesible desde el navegador de Windows** | Puerto `80/TCP` filtrado por el cortafuegos de CentOS. | Abrir servicio HTTP con `sudo firewall-cmd --add-service=http --permanent && sudo firewall-cmd --reload`. |
| **El servicio `httpd` falla al iniciar (`Job failed`)** | Error de sintaxis en archivos de configuración o puerto ocupado. | Ejecutar `sudo apachectl configtest` para localizar la línea exacta del error y corregirla. |
