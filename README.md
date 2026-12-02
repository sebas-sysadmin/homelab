# 🏠 Homelab

Mi servidor casero: qué tengo montado, cómo está conectado y lo que he ido aprendiendo por el camino. Lo voy ampliando poco a poco.

## 🧰 Hardware

- **Servidor:** Lenovo ThinkStation P320
- **Discos:** SSD de 240 GB para el sistema y 4 discos de 320 GB en **ZFS raidz1** para datos
- **Copias de seguridad:** un NVMe de 128 GB reciclado en una caja USB
- **Raspberry Pi 4 (4 GB)** con caja pasiva, en casa de mis padres

## 🗺️ Qué corre en cada sitio

Todo sobre **Proxmox VE**, salvo la Raspberry:

| Máquina | Tipo | Qué hace |
|---|---|---|
| Nextcloud | VM (Ubuntu + Docker) | Nube propia. También hace de *subnet router* de Tailscale |
| Pi-hole | LXC (Debian 12) | DNS y bloqueo de anuncios en casa y en toda la tailnet |
| claude-host | LXC (Debian 12) | Claude Code y el asistente de Telegram |
| monitor | LXC (Debian 12 + Docker) | Beszel (gráficas) y Uptime Kuma (¿está vivo?) |
| bot | LXC (Debian 12) | Bot de avisos de precios, solo lectura |
| raspberry | Raspberry Pi 4 | Pi-hole en casa de mis padres |

Los contenedores LXC son **sin privilegios**, y cada servicio corre con su propio usuario.

## 🌐 Red y acceso remoto

- **Tailscale** en todas las máquinas: llego a todo desde fuera **sin abrir ningún puerto** del router, incluida la casa de mis padres, que está detrás de CGNAT.
- **MagicDNS**: entro por nombre (`ssh proxmox`, `http://pihole/admin`…).
- El **Pi-hole es el DNS de toda la tailnet**, así que el móvil y el portátil bloquean anuncios estén donde estén.
- **SSH sin contraseñas**: llaves y Tailscale SSH, con atajos en `~/.ssh/config`. Las máquinas sin Tailscale se alcanzan saltando por Proxmox (`ProxyJump`).

## 💾 Copias de seguridad

- Copia **semanal** (domingos a las 03:00) de las máquinas con `vzdump` en modo *snapshot* y compresión zstd.
- Se guardan las **3 últimas** en el NVMe externo.
- Los datos grandes (fotos) van aparte; aquí solo se copia el sistema.

## 📊 Monitorización

- **Beszel:** CPU, RAM, disco, red y temperatura de todas las máquinas, incluida la Raspberry de mis padres.
- **Uptime Kuma:** comprueba cada minuto que Nextcloud, los dos Pi-hole y el panel de Proxmox responden.

## 🤖 Asistente de Telegram

Un bot que **solo me responde a mí** y usa **Claude Code** como cerebro:

- Consulta el estado de las máquinas, los Pi-hole y mi calendario de Google.
- Solo puede ejecutar unos scripts de **solo lectura**; todo lo demás (comandos, archivos, internet) está bloqueado.
- Las acciones (pausar el bloqueo de un Pi-hole, reiniciar un contenedor, apuntar un evento) **no las ejecuta la IA**: la IA solo las *pide*, y es el propio programa del bot el que las ejecuta después de que yo pulse ✅.
- Las acciones peligrosas piden además un **código TOTP de 6 cifras**, que el bot borra del chat nada más leerlo.
- Para Proxmox usa un usuario con **permisos mínimos**: solo encender, apagar y reiniciar 4 máquinas concretas.

## 📚 Lecciones aprendidas

- **Antes de culpar al software, mira el hardware.** El wifi de la Raspberry dejaba de funcionar después de cada actualización. Reinstalé tres veces convencido de que era el kernel… y era una tarjeta SD a 2 MB/s. Con un pendrive funcionó a la primera.
- **Choque de redes con Tailscale.** Fuera de casa no llegaba a mi red `192.168.1.x`: la red donde estaba usaba el mismo rango. Solución: usar siempre los nombres o IPs de Tailscale.
- **Mantenimiento físico.** La pasta térmica estaba seca tras años de uso: limpieza y pasta nueva.

## 🚧 Próximos pasos

- [ ] Resumen diario por Telegram (agenda + estado del servidor)
- [ ] Sustituir un disco del pool ZFS que empieza a fallar
- [ ] Probar Grafana + Prometheus
