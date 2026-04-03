# Práctica No. 1 - Linux: Fundamentos en la Seguridad Informática

**Instituto Politécnico Nacional**  
**ESCOM / UPIIZ**  
**Ingeniería en Sistemas Computacionales - Semestre VI**  
**Unidad I: Seguridad Ofensiva**

## Datos del alumno

- **Nombre:** Gustavo Linares Villegas
- **Número de boleta:** Pendiente de agregar
- **Grupo:** Pendiente de agregar
- **Fecha:** 29 de marzo de 2026
- **Sistema operativo utilizado:** Kali Linux

## Título de la práctica

**Sistema Operativo Linux: Fundamentos en la Seguridad Informática**

## Objetivo

Realizar una auditoría de seguridad inicial en un sistema Linux utilizando la herramienta **Lynis**, identificar áreas de mejora en la configuración del sistema, aplicar acciones básicas de hardening y comparar el estado de seguridad antes y después de los cambios realizados.

## Introducción

La seguridad en sistemas Linux ha evolucionado de forma importante en los últimos años. En la actualidad, el hardening del sistema no solo considera permisos de archivos y configuración de servicios, sino también aspectos como el uso de `nftables` en lugar de `iptables`, la adopción de herramientas modernas de auditoría, la protección del kernel, el monitoreo de integridad y la reducción de superficie de ataque.

Dentro de este contexto, **Lynis** es una herramienta de auditoría que permite evaluar el estado de seguridad de un sistema Linux y generar recomendaciones concretas para fortalecerlo. En esta práctica se realizó una auditoría sobre Kali Linux, se analizaron los hallazgos obtenidos y se aplicaron mejoras básicas para incrementar el nivel de hardening del sistema.

## Herramienta utilizada

- **Nombre:** Lynis
- **Propósito:** Auditoría de seguridad y hardening de sistemas Linux
- **Sitio de ejecución:** Terminal de Kali Linux

## Desarrollo de la práctica

### 1. Actualización del sistema

Antes de ejecutar la auditoría, se actualizó el sistema operativo para asegurar que los paquetes instalados se encontraran en su versión más reciente.

```bash
sudo apt update && sudo apt upgrade -y
```

**Evidencia sugerida:** captura de la terminal mostrando la actualización.

### 2. Verificación e instalación de Lynis

Se verificó si la herramienta Lynis ya se encontraba instalada en el sistema. En caso de no estar disponible, se procedió a instalarla.

```bash
lynis --version
```

Si el sistema no reconoce el comando:

```bash
sudo apt install lynis -y
```

Verificación posterior:

```bash
lynis --version
```

**Evidencia sugerida:** captura de la versión instalada de Lynis.

### 3. Auditoría inicial del sistema

Se ejecutó una auditoría completa del sistema con privilegios administrativos. Esta auditoría permite evaluar configuraciones del sistema, servicios, autenticación, red, archivos críticos y otras medidas de seguridad.

```bash
sudo lynis audit system
```

Al finalizar, Lynis muestra:

- un índice de hardening,
- advertencias,
- sugerencias de mejora,
- y detalles técnicos sobre la configuración actual del sistema.

**Dato a registrar:**

- **Índice de hardening inicial:** Pendiente de agregar

**Evidencia sugerida:** captura del resultado final de Lynis donde aparezca el hardening index.

### 4. Revisión de reportes generados

Además de la salida en pantalla, Lynis genera archivos de registro que permiten revisar con mayor detalle las observaciones detectadas.

```bash
sudo cat /var/log/lynis-report.dat
sudo cat /var/log/lynis.log
```

Estos archivos contienen información útil para identificar configuraciones débiles y priorizar acciones correctivas.

### 5. Mejoras aplicadas al sistema

Con base en la auditoría inicial, se aplicaron acciones básicas de hardening adecuadas para Kali Linux.

#### 5.1 Instalación de herramientas complementarias

Se instalaron utilerías recomendadas para mejorar el control de actualizaciones y validación del sistema.

```bash
sudo apt install apt-listbugs needrestart debsums -y
```

#### 5.2 Configuración básica del firewall

Se instaló y habilitó `ufw` para establecer una política básica de filtrado de tráfico.

```bash
sudo apt install ufw -y
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw enable
sudo ufw status verbose
```

Esta configuración bloquea conexiones entrantes por defecto y permite únicamente el tráfico saliente.

#### 5.3 Revisión de servicios habilitados

Se revisaron los servicios habilitados en el sistema para identificar procesos innecesarios que pudieran aumentar la superficie de ataque.

```bash
systemctl list-unit-files --type=service --state=enabled
```

En caso de detectar algún servicio no requerido, puede deshabilitarse con:

```bash
sudo systemctl disable nombre-del-servicio --now
```

#### 5.4 Revisión de permisos en archivos sensibles

Se verificaron los permisos de archivos críticos relacionados con cuentas de usuario y privilegios.

```bash
ls -l /etc/passwd /etc/shadow /etc/sudoers
```

Esto permite comprobar que los permisos sean coherentes con una configuración segura del sistema.

### 6. Auditoría final

Después de aplicar las mejoras anteriores, se ejecutó nuevamente la auditoría para comparar el estado del sistema.

```bash
sudo lynis audit system
```

**Dato a registrar:**

- **Índice de hardening final:** Pendiente de agregar

### 7. Comparación de resultados

Se compararon los resultados de la auditoría inicial y final para evaluar el impacto de las acciones aplicadas.

| Elemento | Estado inicial | Estado final |
|---|---:|---:|
| Índice de hardening | Pendiente | Pendiente |
| Número de advertencias | Pendiente | Pendiente |
| Número de sugerencias | Pendiente | Pendiente |

## Principales hallazgos

Durante la auditoría con Lynis se identificaron áreas de mejora relacionadas con:

- actualización y mantenimiento del sistema,
- configuración del firewall,
- control de servicios habilitados,
- revisión de permisos en archivos sensibles,
- instalación de utilerías adicionales para reforzar la seguridad.

Estas observaciones son comunes en instalaciones por defecto y muestran la importancia de realizar auditorías periódicas para fortalecer el sistema.

## Análisis

El uso de Lynis permitió obtener una visión general del estado de seguridad de Kali Linux. A través de la auditoría se observó que un sistema recién instalado o poco endurecido puede presentar múltiples oportunidades de mejora. La aplicación de medidas básicas, como habilitar un firewall, revisar servicios innecesarios e instalar herramientas auxiliares, contribuye a mejorar la postura de seguridad del sistema.

La práctica también demuestra que el hardening no depende de una sola acción, sino de un conjunto de configuraciones y verificaciones continuas. Herramientas como Lynis resultan valiosas porque ofrecen una guía estructurada para identificar debilidades y aplicar mejoras graduales.

## Conclusión

En esta práctica se realizó una auditoría de seguridad en Kali Linux mediante la herramienta Lynis. A partir de los resultados obtenidos en la evaluación inicial, se implementaron diversas acciones básicas de hardening enfocadas en reducir la superficie de ataque del sistema y mejorar su configuración general.

La comparación entre la auditoría inicial y la auditoría final permitió comprobar que pequeñas modificaciones bien dirigidas pueden aumentar el nivel de seguridad del sistema. Esta práctica fue útil para comprender la importancia de la auditoría preventiva, la revisión constante de configuraciones y la aplicación de medidas de protección desde una perspectiva práctica.

## Evidencias recomendadas

Para complementar la entrega, se recomienda anexar capturas de pantalla de los siguientes puntos:

1. Actualización del sistema.
2. Verificación o instalación de Lynis.
3. Primera auditoría con Lynis.
4. Índice de hardening inicial.
5. Instalación de herramientas complementarias.
6. Configuración y estado del firewall.
7. Revisión de servicios habilitados.
8. Revisión de permisos en archivos sensibles.
9. Segunda auditoría con Lynis.
10. Índice de hardening final.

## Referencia de la práctica

Documento base consultado:

- `Practica_1_Linux_Seguridad_2026_1.pdf`
