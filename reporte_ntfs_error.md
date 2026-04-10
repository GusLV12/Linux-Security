# 🧾 Incidente: Error de montaje de partición NTFS en Ubuntu

## 📌 Descripción

Error al montar partición NTFS en Ubuntu debido a inconsistencia causada
por Windows (hibernación/Fast Startup).

------------------------------------------------------------------------

## 🧠 Causa raíz

-   NTFS en estado dirty/hibernated
-   Fast Startup activo en Windows

------------------------------------------------------------------------

## 🛠️ Resolución

### 1. Reparación en Linux

``` bash
sudo apt install ntfs-3g
sudo ntfsfix /dev/sda2
```

------------------------------------------------------------------------

### 2. Montaje manual

``` bash
sudo mkdir -p /mnt/ssd
sudo mount -t ntfs-3g /dev/sda2 /mnt/ssd
```

------------------------------------------------------------------------

### 3. Bind mount (integración)

``` bash
sudo mkdir -p /media/usuario/Nuby
sudo mount --bind /mnt/ssd /media/usuario/Nuby
```

------------------------------------------------------------------------

## 🔧 Uso avanzado con /proc, /dev, /sys

En escenarios tipo recuperación o chroot:

``` bash
sudo mount /dev/sda2 /mnt
sudo mount --bind /dev /mnt/dev
sudo mount --bind /proc /mnt/proc
sudo mount --bind /sys /mnt/sys
```

Esto permite: - Acceso a dispositivos (/dev) - Procesos del sistema
(/proc) - Información del kernel (/sys)

Útil para: - Reparaciones - chroot - debugging avanzado

------------------------------------------------------------------------

## 🔧 Reparación en Windows

``` cmd
powercfg /h off
chkdsk /f X:
shutdown /s /f /t 0
```

------------------------------------------------------------------------

## 🛡️ Prevención

-   Desactivar Fast Startup
-   No usar hibernación con discos externos
-   Expulsar correctamente dispositivos

------------------------------------------------------------------------

## ⚡ Conclusión

Problema causado por incompatibilidad NTFS entre Windows y Linux.
