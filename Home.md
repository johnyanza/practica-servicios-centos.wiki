# Práctica 3: La Línea de Comando para Levantar Servicios en Red

**Asignatura:** Sistemas Operativos I (Linux) - NRC 4292 (TICS-00087)  
**Institución:** Universidad de Cuenca (Campus Balzay)  
**Docente:** Ing. Jonnathan F. Nivicela A.  
**Estudiante:** John Yanza  

---

## Descripción General
Este repositorio documenta mediante un **Runbook Técnico de Operaciones y Validación** el despliegue, aseguramiento y pruebas de aceptación de cuatro servicios críticos de red sobre una máquina virtual **CentOS Stream** (`ucuencatec` - `10.21.165.226`) configurada en red Puente (*Bridge*):

* **01-SSH:** Administración remota segura mediante OpenSSH y MobaXterm.
* **02-NTP:** Sincronización horaria corporativa con `chronyd` entre servidor Linux y cliente Windows.
* **03-FTP:** Transferencia controlada de archivos mediante `vsftpd` con cuentas restringidas.
* **04-HTTP:** Publicación de contenido web personalizado mediante servidor Apache (`httpd`).

Cada pestaña detalla la arquitectura de red, la configuración del servicio, las políticas aplicadas en **Firewalld** y **SELinux**, las evidencias de validación (QA) y un plan de contingencia (*troubleshooting*) ante incidentes comunes en producción.
