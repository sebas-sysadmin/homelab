# 🏠 Homelab

Mi servidor casero: qué tengo montado, cómo está conectado y lo que he ido aprendiendo por el camino. Empezó con una nube propia y un Pi-hole, y ahora es sobre todo un laboratorio de **IA local, automatización y agentes**. Lo voy ampliando poco a poco.

## 🧰 Hardware

- **Servidor:** Lenovo ThinkStation P320 con **Proxmox VE**
  - SSD de 240 GB para el sistema y las máquinas
  - Disco externo para las copias de seguridad
- **PC de IA:** i5-10400F, 32 GB de RAM y una GTX 1660 Super (6 GB), con Ubuntu Server. Se enciende y se apaga solo con Wake-on-LAN cuando hace falta. *Llega una RTX 3060 de 12 GB, y la idea es poner dos.*
- **Raspberry Pi 4 (4 GB)** con caja pasiva, en casa de mis padres

## 🗺️ Qué corre en cada sitio

| Máquina | Tipo | Qué hace |
|---|---|---|
| pfsense-lab | VM | Laboratorio de pfSense en una red aislada |
| pihole | LXC | DNS y bloqueo de anuncios de casa |
| maximus | LXC | Asistente de Telegram (Claude Code como cerebro) |
| monitor | LXC + Docker | Beszel, Uptime Kuma y SearXNG |
| polywatch | LXC | Vigía de mercados de predicción, **solo lectura** |
| trading | LXC | Trading **en papel** con IA y base de datos de mercado |
| n8n | LXC + Docker | Automatizaciones |
| claude-dev | LXC | Agente de Claude Code trabajando en el repo del trading |
| polypapel | LXC | Agente de Claude Code con predicciones **en papel** |
| ia | PC físico | Ollama + Open WebUI con modelos locales |
| raspberry | Raspberry Pi 4 | Pi-hole en casa de mis padres |

Los contenedores LXC son **sin privilegios**, cada servicio corre con su propio usuario y lo experimental vive **separado** de lo que tiene permisos importantes.

## 🌐 Red y acceso remoto

- **Tailscale**: llego a todo desde fuera **sin abrir ningún puerto** del router, incluida la casa de mis padres, que está detrás de CGNAT.
- **IPs reservadas por DHCP** en el router para cada servicio.
- **SSH sin contraseñas**, con llaves y atajos en `~/.ssh/config`.
- El PC de IA tiene firewall (ufw): Ollama solo se alcanza por Tailscale.

## 🧠 IA local

- **Ollama** con modelos pequeños (Qwen, Gemma, Llama) y **Open WebUI** con búsqueda web propia (SearXNG) y RAG.
- **Informe diario de seguridad**: cada mañana el Proxmox recoge intentos de acceso, errores, SMART de los discos y actualizaciones; un modelo local lo resume y me llega por Telegram con un **semáforo**.
  - El color mínimo lo ponen **reglas fijas**: la IA puede subirlo, nunca bajarlo. Lo cambié después de que la IA pusiera verde con un disco fallando.

## 🤖 Agentes y asistente

**Asistente de Telegram** que **solo me responde a mí**:
- Consulta el estado de las máquinas, los Pi-hole, el PC de IA y mi calendario.
- La IA solo **pide** las acciones; las ejecuta el propio programa después de que yo pulse ✅. Las peligrosas piden además un **código TOTP**.
- En Proxmox usa un usuario con **permisos mínimos** (encender y apagar tres máquinas concretas).

**Dos agentes de Claude Code** en contenedores separados, cada uno con su repo privado y dentro de `tmux` para que sigan trabajando aunque cierre el portátil:
- Trabajan solos por horas y apuntan todo en una bitácora del repo.
- Solo pueden lanzar una **lista cerrada de órdenes** en la máquina del trading. Ampliarla pide mi OK.
- Las claves no las ven nunca: las pongo yo en el `.env`.

## 📈 Laboratorio de trading (todo en papel)

No es para ganar dinero, es para aprender a **medir sin engañarme**:
- Base de datos de mercado desde 2007 con precios, noticias e indicadores, actualizada sola dos veces al día.
- Agentes de IA (TradingAgents con modelos locales) que analizan acciones, y un **examen** con el criterio de aprobado fijado **antes** de ver resultados: 100 compras mínimo, intervalo de confianza por encima de 0, comparación con una regla simple y semanas reservadas que no se tocan hasta el final.
- Las noticias y los datos de empresa solo entran si se publicaron **antes** de la fecha analizada, para que la IA no "vea el futuro".
- De momento ningún modelo ha aprobado. Y eso también es un resultado.
- Un segundo examen con mercados de predicción: cada mañana se recogen mercados nuevos y un modelo da su probabilidad **sin ver el precio**. Se evalúa a las 8 semanas.

## 💾 Copias de seguridad

- Copia **semanal** de todas las máquinas con `vzdump` (snapshot + zstd), guardando las 3 últimas en el disco externo.
- Copia **diaria** de la máquina del examen de predicciones, para no perder días de datos.

## 📊 Monitorización

- **Beszel:** CPU, RAM, disco, temperatura y GPU de todas las máquinas, incluida la Raspberry de mis padres.
- **Uptime Kuma:** comprueba que los Pi-hole, el Proxmox, la Raspberry y el PC de IA responden.
- Avisos por Telegram si falla una tarea programada.

## 📚 Lecciones aprendidas

- **Antes de culpar al software, mira el hardware.** El wifi de la Raspberry dejaba de funcionar después de cada actualización. Reinstalé tres veces convencido de que era el kernel… y era una tarjeta SD a 2 MB/s.
- **Un DHCP de laboratorio rompe la red de casa.** El pfSense de pruebas repartió IPs en la red real y el iPad se quedó sin internet. Ahora los laboratorios van en un puente aislado.
- **Las cuentas las hace el código, no la IA.** Un modelo puede confundir el Sí con el No o poner verde con un disco fallando.
- **Proxmox reutiliza los números de las máquinas borradas.** Al borrar una, hay que revisar quién la nombraba (bots, monitores, copias).
- **Una ventaja con pocos datos suele ser suerte.** Un modelo empezó ganando un +2 % y, según entraban semanas, fue bajando hacia cero.
- **Choque de redes con Tailscale.** Fuera de casa no llegaba a mi `192.168.1.x` porque la red donde estaba usaba el mismo rango. Solución: usar los nombres de Tailscale.

## 🚧 Próximos pasos

- [ ] Montar la RTX 3060 y probar modelos más grandes (y después, una segunda gráfica)
- [ ] Analizador de trading propio y más rápido, con datos de empresa sin "ver el futuro"
- [ ] pfSense en un mini PC como router principal
- [ ] Sacar el disco viejo que estaba fallando
