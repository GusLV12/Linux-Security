# Prácticas de Seguridad en Linux – Resumen de Herramientas y Evidencia

---

## 1. Lynis

### ¿Para qué sirve?

Lynis es una herramienta de auditoría que evalúa el nivel de seguridad del sistema mediante pruebas automatizadas, generando recomendaciones de hardening.

### Evidencia a mostrar

```bash
sudo lynis audit system
```

### Archivos relevantes

```bash
/var/log/lynis.log
/var/log/lynis-report.dat
```

---

## 2. SSH

### ¿Para qué sirve?

Permite acceso remoto seguro al sistema mediante cifrado y autenticación.

### Evidencia a mostrar

```bash
sudo systemctl status ssh
```

```bash
ss -tuln | grep 22
```

### Archivos relevantes

```bash
/etc/ssh/sshd_config
```

---

## 3. nftables

### ¿Para qué sirve?

Sistema de firewall que controla el tráfico de red mediante reglas definidas.

### Evidencia a mostrar

```bash
sudo nft list ruleset
```

```bash
sudo systemctl status nftables
```

### Archivos relevantes

```bash
/etc/nftables.conf
```

---

## 4. OpenSCAP

### ¿Para qué sirve?

Evalúa el cumplimiento de estándares de seguridad como CIS Benchmarks.

### Evidencia a mostrar

```bash
oscap xccdf eval --profile cis_level1_server ...
```

### Archivos relevantes

Reporte generado en HTML o XML.

---

## 5. AppArmor

### ¿Para qué sirve?

Sistema de control de acceso obligatorio (MAC) que restringe el comportamiento de aplicaciones.

### Evidencia a mostrar

```bash
sudo aa-status
```

```bash
sudo dmesg | grep apparmor
```

### Archivos relevantes

```bash
/etc/apparmor.d/
/etc/apparmor.d/usr.sbin.nginx
```

---

## 6. AIDE

### ¿Para qué sirve?

Monitorea la integridad de archivos del sistema detectando cambios no autorizados.

### Evidencia a mostrar

```bash
sudo aide --check
```

### Archivos relevantes

```bash
/var/lib/aide/aide.db
/etc/aide/aide.conf
```

---

## 7. Podman

### ¿Para qué sirve?

Permite ejecutar contenedores de forma segura sin necesidad de daemon.

### Evidencia a mostrar

```bash
podman ps
```

```bash
podman inspect <container_id>
```

---

## 8. Nginx

### ¿Para qué sirve?

Servidor web utilizado para servir contenido HTTP.

### Evidencia a mostrar

```bash
sudo nginx -t
```

```bash
sudo systemctl status nginx
```

```bash
curl http://localhost
```

### Archivos relevantes

```bash
/etc/nginx/nginx.conf
/etc/nginx/sites-available/
/etc/nginx/sites-enabled/
```

---

## 9. sysctl (Hardening del kernel)

### ¿Para qué sirve?

Permite modificar parámetros del kernel en tiempo real para mejorar la seguridad del sistema.

### Evidencia a mostrar

```bash
sudo sysctl --system
```

```bash
sysctl -a | grep -E "randomize|kptr|dmesg|syncookies|io_uring"
```

### Archivos relevantes

```bash
/etc/sysctl.d/99-hardening.conf
```

---

## 10. auditd

### ¿Para qué sirve?

Sistema de auditoría que registra eventos de seguridad a nivel kernel.

### Evidencia a mostrar

```bash
sudo systemctl status auditd
```

```bash
sudo auditctl -l
```

---

## 11. ausearch

### ¿Para qué sirve?

Permite buscar eventos específicos dentro de los logs generados por auditd.

### Evidencia a mostrar

```bash
sudo ausearch -k identity
```

```bash
sudo ausearch -k exec_commands
```

---

## 12. aureport

### ¿Para qué sirve?

Genera reportes resumidos de eventos auditados.

### Evidencia a mostrar

```bash
sudo aureport --summary
```

```bash
sudo aureport -x
```

---

## 13. Archivos de auditoría

### ¿Para qué sirven?

Almacenan todos los eventos registrados por auditd.

### Evidencia a mostrar

```bash
sudo cat /var/log/audit/audit.log | tail
```

---

## 14. Reglas de auditoría

### ¿Para qué sirven?

Definen qué eventos serán monitoreados por auditd.

### Evidencia a mostrar

```bash
cat /etc/audit/rules.d/audit.rules
```

---

## Conclusión

Se implementaron herramientas de seguridad para auditoría, hardening y monitoreo del sistema Linux.
Se validó su funcionamiento mediante comandos de verificación, revisión de archivos de configuración y análisis de logs del sistema.

---
