---
name: "pine-peer-ssh"
description: "Use this when connecting a Grok Bot to a user's local Pine instance over SSH via Tailscale userspace networking, replicating the peer bridge from pine-hub/docs/sesion-1-peer.md."
---
# Conectar un bot a una sesión local de Pine por SSH sobre Tailscale

Guía base de referencia (arquitectura de peers de Pine, roles y comandos de diagnóstico):
- https://github.com/robert-flo/pine-hub/blob/main/docs/sesion-1-peer.md

## Por qué SSH sobre Tailscale (en lugar de invite WebRTC)
En la computadora en la nube del bot, el egress proxy (`198.18.0.53`) bloquea UDP saliente, así que los enlaces `pine://peer#...` fallan en el handshake ICE/STUN aunque la señalización WebSocket pase. En cambio, TCP sobre Tailscale en modo `userspace-networking` + `pine peer add <alias> --ssh <host>` funciona directo, sin abrir puertos en el router y con acceso restringido únicamente a `pine peer stdio`.

## Requisitos previos
1. En la computadora del bot:
   - `@pmndre/pine` instalado (p. ej. `npm install -g @pmndre/pine` con prefix en `~/.local` o similar) y un `PINE_HOME` persistente (p. ej. `/workspace/pine-home`) con daemon activo (`pine start`).
   - Binarios estáticos de Tailscale en `/workspace/tailscale/bin/{tailscale,tailscaled}` (sin necesidad de root ni `/dev/net/tun`).
2. En la PC local del usuario (solo con su orden expresa si toca `~/.ssh` o servicios del sistema):
   - Pine corriendo (`pine service` o `pine start`) y binario `pine` en una ruta fija (p. ej. `/home/<user>/.local/bin/pine`).
   - `tailscaled` autenticado en la misma tailnet y `sshd` activo.

## Pasos de configuración

### 1. Levantar Tailscale en modo userspace en la computadora del bot
```bash
mkdir -p /workspace/tailscale/state
nohup /workspace/tailscale/bin/tailscaled \
  --tun=userspace-networking \
  --statedir=/workspace/tailscale/state \
  --socket=/workspace/tailscale/tailscaled.sock \
  --socks5-server=localhost:1055 \
  >/workspace/tailscale/tailscaled.log 2>&1 &

/workspace/tailscale/bin/tailscale \
  --socket=/workspace/tailscale/tailscaled.sock \
  up --hostname=<nombre-del-nodo>
```
Compartir la URL de autenticación que imprime `tailscale up` para que el usuario la apruebe en su tailnet. Confirmar luego con `tailscale status` la IP `100.x.y.z` de la PC local.

### 2. Llave SSH dedicada y restringida a `pine peer stdio`
Generar una llave `ed25519` exclusiva en el `PINE_HOME` del bot:
```bash
ssh-keygen -t ed25519 -N "" -f /workspace/pine-home/id_ed25519_pine_pc -C "bot-pine-peer"
```
Con orden expresa del usuario (respaldando `~/.ssh/authorized_keys` y registrando el cambio en la bitácora del sistema si aplica), agregar la llave pública en `~/.ssh/authorized_keys` de la PC local **restringida al comando exacto**:
```text
command="/home/<user>/.local/bin/pine peer stdio",restrict ssh-ed25519 <PUBKEY> bot-pine-peer
```
Esto garantiza que esa llave solo puede abrir el canal stdio de Pine y no da shell interactiva ni port forwarding.

### 3. Proxy SOCKS5 mínimo y `~/.ssh/config` en la computadora del bot
Crear `/workspace/tailscale/bin/ts-socks5-proxy.py` (Python 3 stdlib, sin dependencias externas) que conecte por SOCKS5 a `127.0.0.1:1055` hacia `%h:%p`, y declarar el host en `/home/box/.ssh/config`:
```sshconfig
Host pine-pc
  HostName <IP_TAILSCALE_PC>
  User <user>
  IdentityFile /workspace/pine-home/id_ed25519_pine_pc
  IdentitiesOnly yes
  StrictHostKeyChecking accept-new
  UserKnownHostsFile /workspace/pine-home/known_hosts
  ServerAliveInterval 15
  ServerAliveCountMax 3
  ProxyCommand /usr/bin/python3 /workspace/tailscale/bin/ts-socks5-proxy.py %h %p
```

### 4. Emparejar y verificar
```bash
export PINE_HOME=/workspace/pine-home
pine peer add pc --ssh pine-pc --trust owner
pine peer status
```
Éxito esperado: `"transport": "ssh"`, `"online": true` y la lista `remoteAgents` poblada (p. ej. `englead@pc`, `main@pc`, `pine-tutor@pc`). A partir de ahí podés enviar mensajes y monitorear agentes remotos con `pine send <agente>@pc "<mensaje>"` o revisar estado con `pine peer status` y `pine events`.

### 5. Reanudación tras reinicio del contenedor
Ejecutar `/workspace/pine-home/start-bridge.sh` para volver a levantar `tailscaled` (userspace + SOCKS5 `127.0.0.1:1055`) y `pine start` conservando el estado persistido en `/workspace/tailscale/state` y `/workspace/pine-home`.
