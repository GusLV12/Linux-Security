# Práctica No. 1 - Guía paso a paso para exponer los laboratorios en Ubuntu

## Propósito de esta guía

Este documento está pensado para explicar, laboratorio por laboratorio, qué comandos ejecutar, qué archivos revisar, qué directorios mostrar y qué resultados deben observarse en la terminal o en el navegador.

La idea no es repetir la práctica completa, sino dejar únicamente lo necesario para demostrar que cada laboratorio fue realizado y entendido.

---

## LABORATORIO 1 — Auditoría de seguridad con Lynis

### 1. Actualización del sistema

Antes de auditorías o análisis de seguridad, primero se actualiza el sistema para que la revisión se haga sobre paquetes recientes.

```bash
sudo apt update
sudo apt upgrade -y
```

### 2. Verificación e instalación de Lynis

Aquí se valida si Lynis ya está disponible y, si no lo está, se instala.

```bash
lynis --version
sudo apt install lynis -y
lynis --version
```

### 3. Ejecución de la auditoría

Este es el comando principal del laboratorio.

```bash
sudo lynis audit system
```

### 4. Revisión de reportes generados

Después de ejecutar Lynis, se revisan los archivos de salida que genera para obtener hallazgos, advertencias y sugerencias.

```bash
sudo cat /var/log/lynis-report.dat
sudo cat /var/log/lynis.log
sudo grep -E "hardening_index|warning|suggestion" /var/log/lynis-report.dat
```

### 5. Paquetes recomendados por la auditoría

Lynis puede sugerir herramientas adicionales para reforzar seguridad o mejorar el análisis.

```bash
sudo apt install apt-listbugs needrestart debsums -y
```

### 6. Firewall básico con UFW

Se usa para mostrar una medida adicional de endurecimiento.

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

### 7. Verificación de servicios habilitados

Sirve para mostrar qué servicios del sistema arrancan automáticamente.

```bash
systemctl list-unit-files --type=service --state=enabled
```

### 8. Revisión de archivos sensibles

Estos archivos son importantes porque contienen usuarios, contraseñas cifradas y privilegios.

```bash
ls -l /etc/passwd /etc/shadow /etc/sudoers
```

### 9. Ajustes de hardening a nivel kernel

Se modifica un archivo de configuración de `sysctl`.

```bash
sudo nano /etc/sysctl.d/99-hardening.conf
```

Contenido importante:

```bash
kernel.randomize_va_space=2
kernel.kptr_restrict=1
kernel.dmesg_restrict=1
net.ipv4.tcp_syncookies=1
```

### 10. Aplicación de parámetros del kernel

```bash
sudo sysctl --system
```

### 11. Reejecución de Lynis

Esto sirve para comparar resultados antes y después de los cambios.

```bash
sudo lynis audit system
```

### Qué debes explicar en la exposición

Debes mencionar que Lynis revisa el sistema completo, genera reportes, detecta hallazgos y propone mejoras. También debes mostrar que revisaste los archivos de log y que aplicaste medidas básicas como UFW y sysctl.

---

## LABORATORIO 2 — Hardening de SSH en Ubuntu

### 1. Instalación del servicio SSH

```bash
sudo apt update
sudo apt install openssh-server -y
```

### 2. Activación y verificación del servicio

```bash
sudo systemctl enable ssh
sudo systemctl start ssh
sudo systemctl status ssh
```

El estado esperado es:

```bash
active (running)
```

### 3. Generación de claves Ed25519

```bash
ssh-keygen -t ed25519
```

Archivos generados en el directorio del usuario:

```bash
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

### 4. Archivo de configuración de SSH

Este archivo se edita para permitir o restringir autenticación.

```bash
sudo nano /etc/ssh/sshd_config
```

### 5. Habilitar autenticación por contraseña temporalmente

Esto se hizo para poder copiar la llave pública al sistema.

```bash
PasswordAuthentication yes
```

### 6. Reiniciar el servicio SSH

```bash
sudo systemctl restart ssh
```

### 7. Copiar la clave pública al mismo equipo

```bash
ssh-copy-id kinato@localhost
```

La clave queda registrada en:

```bash
~/.ssh/authorized_keys
```

### 8. Probar conexión SSH local

```bash
ssh localhost
```

### 9. Endurecimiento final del archivo sshd_config

Después de validar acceso con llave, se deshabilita el acceso por contraseña y se ajustan parámetros.

```bash
PasswordAuthentication no
PermitRootLogin no
MaxAuthTries 3
LoginGraceTime 30
```

### 10. Reiniciar y verificar configuración final

```bash
sudo systemctl restart ssh
sudo sshd -T
```

### 11. Línea adicional de algoritmos KEX

```bash
KexAlgorithms mlkem768x25519-sha256,sntrup761x25519-sha512
```

### Qué debes explicar en la exposición

Debes explicar que primero habilitaste SSH, luego generaste llaves, después copiaste la llave pública, probaste acceso por `localhost` y finalmente endureciste el servicio deshabilitando la contraseña y el acceso root.

---

## LABORATORIO 3 — Firewall con nftables

### 1. Instalación de nftables

```bash
sudo apt update
sudo apt install nftables -y
```

### 2. Activación del servicio

```bash
sudo systemctl enable nftables
sudo systemctl start nftables
```

### 3. Archivo principal de configuración

```bash
sudo nano /etc/nftables.conf
```

Contenido clave:

```bash
#!/usr/sbin/nft -f

flush ruleset

table inet filter {
    chain input {
        type filter hook input priority 0;

        ct state established,related accept
        iif lo accept
        tcp dport 22 limit rate 4/minute accept
        tcp dport {80,443} accept
        counter drop
    }
}
```

### 4. Aplicar reglas

```bash
sudo systemctl restart nftables
```

### 5. Verificar reglas activas

```bash
sudo nft list ruleset
```

### 6. Validación de puertos y conectividad

```bash
sudo ss -tlnp
ssh localhost
```

### Qué debes explicar en la exposición

Debes indicar que el firewall permite conexiones ya establecidas, loopback, SSH y HTTP/HTTPS, y que todo lo demás se bloquea por defecto.

---

## LABORATORIO 4 — Escaneo de cumplimiento con OpenSCAP

### 1. Instalación de herramientas

```bash
sudo apt update
sudo apt install openscap-scanner ssg-base ssg-applications -y
```

### 2. Búsqueda de archivos SCAP en el sistema

```bash
find /usr/share -name "*ssg*.xml"
```

Archivo importante encontrado:

```bash
/usr/share/xml/scap/ssg/content/ssg-firefox-xccdf.xml
```

### 3. Ver perfiles disponibles dentro del contenido

```bash
oscap info /usr/share/xml/scap/ssg/content/ssg-firefox-xccdf.xml
```

Perfiles que debes mencionar:

* `xccdf_org.ssgproject.content_profile_stig`
* `xccdf_org.ssgproject.content_profile_pci-dss`
* `xccdf_org.ssgproject.content_profile_ospp`

### 4. Ejecución del escaneo

```bash
sudo oscap xccdf eval \
--profile xccdf_org.ssgproject.content_profile_stig \
--report report.html \
/usr/share/xml/scap/ssg/content/ssg-firefox-xccdf.xml
```

### 5. Abrir el reporte generado

```bash
xdg-open report.html
```

### Qué debes explicar en la exposición

Debes mostrar que localizaste el contenido SCAP, identificaste perfiles y generaste un reporte HTML con hallazgos de cumplimiento.

---

## LABORATORIO 5 — AppArmor y control de acceso obligatorio

### 1. Verificar estado de AppArmor

```bash
sudo aa-status
```

### 2. Intento inicial con nginx

```bash
sudo aa-genprof /usr/bin/nginx
```

Error observado:

```bash
ERROR: /usr/bin/nginx no existe
```

### 3. Instalar nginx

```bash
sudo apt install nginx -y
```

### 4. Verificar ubicación correcta del binario

```bash
which nginx
```

Resultado esperado:

```bash
/usr/sbin/nginx
```

### 5. Generar perfil correcto

```bash
sudo aa-genprof /usr/sbin/nginx
```

### 6. Iniciar el servicio para que AppArmor observe accesos

```bash
sudo systemctl start nginx
curl localhost
```

### 7. Durante el asistente de AppArmor

Debes responder con:

```bash
A
```

para permitir accesos necesarios.

### 8. Verificación final

```bash
sudo aa-status
curl localhost
```

### Qué debes explicar en la exposición

Debes explicar que primero hubo un error por ruta incorrecta, luego se instaló nginx, se detectó el binario correcto y se generó el perfil con AppArmor mientras el servidor respondía en `localhost`.

---

## LABORATORIO 6 — Monitoreo de integridad con AIDE

### 1. Instalación de AIDE

```bash
sudo apt update
sudo apt install aide -y
```

### 2. Problema inicial al ejecutar la inicialización

```bash
sudo aideinit
```

### 3. Archivo principal de configuración

```bash
sudo nano /etc/aide/aide.conf
```

### 4. Ajustes importantes en la configuración

Se deshabilitó la inclusión automática de reglas:

```bash
#@@x_include /etc/aide/aide.conf.d ^[a-zA-Z0-9_-]+$
```

Se definió una regla fuerte de verificación:

```bash
NORMAL = p+i+n+u+g+s+m+c+sha256
```

Se limitaron directorios a revisar:

```bash
/etc    NORMAL
/bin    NORMAL
/sbin   NORMAL
/usr/bin NORMAL
/usr/sbin NORMAL
```

Se excluyeron directorios dinámicos:

```bash
!/proc
!/sys
!/dev
!/run
!/tmp
!/var
!/home
```

### 5. Inicialización optimizada

```bash
sudo nice -n 19 ionice -c3 aideinit
```

Base de datos generada:

```bash
/var/lib/aide/aide.db.new
```

### 6. Activar la base de datos

```bash
sudo mv /var/lib/aide/aide.db.new /var/lib/aide/aide.db
```

### 7. Simular un cambio en un archivo crítico

```bash
echo "modificacion prueba" | sudo tee -a /etc/hosts
```

### 8. Ejecutar la verificación de integridad

```bash
sudo aide --config /etc/aide/aide.conf --check > aide_report.txt
```

### 9. Automatización con cron

```bash
sudo nano /etc/cron.d/aide
```

Contenido:

```bash
0 2 * * * root /usr/bin/aide --config /etc/aide/aide.conf --check
```

### Qué debes explicar en la exposición

Debes explicar que AIDE compara el estado actual del sistema contra una base de referencia, detecta cambios y puede automatizarse con cron para revisar integridad todos los días.

---

## LABORATORIO 7 — Contenedores con Podman

### 1. Instalación de Podman

```bash
sudo apt update
sudo apt install podman -y
```

### 2. Verificar versión

```bash
podman --version
```

### 3. Ejecutar contenedor de prueba

```bash
podman run hello-world
```

### 4. Ejecutar contenedor interactivo

```bash
podman run -it ubuntu bash
```

### 5. Comandos dentro del contenedor

```bash
whoami
ls /
cat /etc/os-release
```

### 6. Salir del contenedor

```bash
exit
```

### 7. Revisar contenedores existentes

```bash
podman ps -a
```

### 8. Reiniciar un contenedor detenido

```bash
podman start -ai a962a9f786ea
podman start -ai youthful_wilson
podman start a962a9f786ea
```

### 9. Entrar nuevamente con exec

```bash
podman exec -it a962a9f786ea bash
```

### Qué debes explicar en la exposición

Debes mostrar que Podman permitió crear, listar, detener, arrancar y volver a entrar a contenedores, además de comprobar que dentro del contenedor se puede ver el sistema operativo y ejecutar comandos básicos.

---

## LABORATORIO 8 — Configuración y hardening de nginx

### 1. Instalar nginx

```bash
sudo apt update
sudo apt install nginx -y
```

### 2. Ver el error inicial del servicio

```bash
sudo systemctl status nginx
```

Error observado:

```bash
open() "/etc/nginx/nginx.conf" failed (13: Permission denied)
```

### 3. Revisar permisos del archivo de configuración

```bash
ls -l /etc/nginx/nginx.conf
```

### 4. Corregir permisos y propietario

```bash
sudo chmod 644 /etc/nginx/nginx.conf
sudo chown root:root /etc/nginx/nginx.conf
```

### 5. Revisar permisos del directorio nginx

```bash
ls -ld /etc/nginx
```

Corrección aplicada:

```bash
sudo chmod 755 /etc/nginx
```

### 6. Revisar atributos extendidos

```bash
lsattr /etc/nginx/nginx.conf
sudo chattr -i /etc/nginx/nginx.conf
```

### 7. Revisar ACLs

```bash
getfacl /etc/nginx/nginx.conf
sudo setfacl -b /etc/nginx/nginx.conf
```

### 8. Revisar mensajes del kernel

```bash
sudo dmesg | grep nginx
```

### 9. Revisar perfiles AppArmor

```bash
ls /etc/apparmor.d/ | grep nginx
```

### 10. Deshabilitar temporalmente el perfil de AppArmor

```bash
sudo mv /etc/apparmor.d/usr.sbin.nginx /etc/apparmor.d/usr.sbin.nginx.disabled
sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.nginx.disabled
```

### 11. Verificar estado de AppArmor y nginx

```bash
sudo aa-status | grep nginx
sudo nginx -t
```

Resultado esperado de prueba:

```bash
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

### 12. Reiniciar y probar en navegador

```bash
sudo systemctl restart nginx
curl http://localhost
```

### 13. Comandos adicionales usados en la depuración

```bash
sudo apt install nginx -y
sudo systemctl status nginx
sudo nginx -t
sudo systemctl restart nginx
sudo dmesg | grep nginx
sudo aa-status
sudo apparmor_parser -R /etc/apparmor.d/usr.sbin.nginx.disabled
```

### Qué debes explicar en la exposición

Debes explicar que el problema no solo era de permisos clásicos, sino también de AppArmor. La verificación final se hace con `nginx -t` y `curl http://localhost`.

---

## LABORATORIO 9 — Hardening de parámetros del kernel

### 1. Crear archivo de configuración

```bash
sudo nano /etc/sysctl.d/99-hardening.conf
```

### 2. Parámetros configurados

```bash
kernel.randomize_va_space = 2
kernel.kptr_restrict = 2
kernel.dmesg_restrict = 1
net.ipv4.tcp_syncookies = 1
kernel.io_uring_disabled = 2
```

### 3. Aplicar configuración

```bash
sudo sysctl --system
```

### 4. Verificar parámetros uno por uno

```bash
sysctl kernel.randomize_va_space
sysctl kernel.kptr_restrict
sysctl kernel.dmesg_restrict
sysctl net.ipv4.tcp_syncookies
sysctl kernel.io_uring_disabled
```

### 5. Pruebas de verificación

```bash
dmesg
cat /proc/sys/kernel/randomize_va_space
cat /etc/sysctl.d/99-hardening.conf
sudo sysctl --system
sysctl -a | grep -E "randomize|kptr|dmesg|syncookies|io_uring"
dmesg
```

### 6. Error esperado al consultar mensajes restringidos

```bash
Operation not permitted
```

### Qué debes explicar en la exposición

Debes explicar que estos parámetros reducen exposición del kernel, activan protecciones de memoria y restringen información sensible del sistema.

---

## LABORATORIO 10 — Análisis de logs con auditd

### 1. Instalar auditoría

```bash
sudo apt update
sudo apt install auditd audispd-plugins -y
```

### 2. Habilitar y arrancar el servicio

```bash
sudo systemctl enable auditd
sudo systemctl start auditd
sudo systemctl status auditd
```

El estado esperado es:

```bash
active (running)
```

### 3. Editar reglas de auditoría

```bash
sudo nano /etc/audit/rules.d/audit.rules
```

### 4. Reglas importantes

```bash
-w /etc/passwd -p wa -k identity
-w /etc/shadow -p wa -k identity
-w /etc/sudoers -p wa -k actions
-a always,exit -F arch=b64 -S execve -k exec_commands
```

### 5. Cargar reglas

```bash
sudo augenrules --load
sudo systemctl restart auditd
```

### 6. Simulación de eventos

```bash
sudo touch /etc/passwd
ls
whoami
sudo ls
```

### 7. Buscar eventos por clave

```bash
sudo ausearch -k identity
sudo ausearch -k exec_commands
sudo ausearch -k identity --start today
```

### 8. Generar reportes

```bash
sudo aureport --summary
sudo aureport -x
```

### 9. Bloquear edición de reglas

```bash
sudo nano /etc/audit/rules.d/audit.rules
```

Agregar:

```bash
-e 2
```

Luego aplicar otra vez:

```bash
sudo augenrules --load
```

### 10. Archivos y comandos de apoyo

```bash
/var/log/audit/audit.log
sudo systemctl status auditd
sudo auditctl -l
sudo ausearch -k identity
sudo ausearch -k exec_commands
sudo aureport -x
```

### Qué debes explicar en la exposición

Debes explicar que auditd registra eventos del sistema, que las reglas vigilan archivos sensibles y ejecución de comandos, y que los reportes se consultan con `ausearch` y `aureport`.

---

## Comparación de resultados con Lynis

Esta parte se puede usar para mostrar evolución entre la primera ejecución y la revisión final.

```bash
Índice de hardening
Número de advertencias
Número de sugerencias
```

Si no tienes valores finales exactos, puedes explicarlo de forma cualitativa: se redujeron hallazgos, se aplicaron medidas de hardening y se reforzó la configuración del sistema.

---

## Orden sugerido para exponer

1. Explicar el objetivo general de la práctica.
2. Mostrar el laboratorio 1 con Lynis como base de auditoría.
3. Continuar con SSH, firewall y OpenSCAP.
4. Luego AppArmor, AIDE y Podman.
5. Después nginx, hardening del kernel y auditd.
6. Terminar con conclusión técnica y comparación de resultados.

---

## Archivos y rutas que conviene memorizar

* `/var/log/lynis-report.dat`
* `/var/log/lynis.log`
* `/etc/sysctl.d/99-hardening.conf`
* `/etc/ssh/sshd_config`
* `~/.ssh/authorized_keys`
* `/etc/nftables.conf`
* `/usr/share/xml/scap/ssg/content/ssg-firefox-xccdf.xml`
* `/etc/aide/aide.conf`
* `/var/lib/aide/aide.db`
* `/etc/cron.d/aide`
* `/etc/nginx/nginx.conf`
* `/etc/apparmor.d/usr.sbin.nginx`
* `/etc/audit/rules.d/audit.rules`
* `/var/log/audit/audit.log`

---

## Nota final para la exposición

Cuando te pregunten por un laboratorio, no expliques solo el comando. Di también:

* qué archivo revisaste,
* por qué ese comando era necesario,
* qué resultado esperabas,
* y cómo comprobaste que funcionó.

Eso te ayuda a demostrar que sí entiendes la ejecución y la validación de cada laboratorio.
