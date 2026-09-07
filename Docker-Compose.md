# Docker Compose

## Publicación con Traefik (por defecto)

El stack **no expone puertos al host**. Traefik lo enruta por la red externa
`proxy` gracias a los `labels`:

```yaml
    labels:
      - "traefik.enable=true"
      - "traefik.http.routers.librespeed.rule=Host(`speedtest.pc.lab`)"
      - "traefik.http.routers.librespeed.entrypoints=websecure"   # 443
      - "traefik.http.routers.librespeed.tls=true"                # TLS lo termina Traefik
      - "traefik.http.services.librespeed.loadbalancer.server.port=80"  # puerto interno del contenedor
    networks:
      - proxy
```

| Label | Para qué |
|---|---|
| `traefik.enable=true` | Traefik solo mira contenedores que lo piden explícitamente |
| `...rule=Host(...)` | Dominio que responde este servicio |
| `...entrypoints=websecure` | Escucha en el entrypoint 443 de Traefik |
| `...tls=true` | Traefik sirve HTTPS (certificado wildcard `*.pc.lab`) |
| `...loadbalancer.server.port=80` | A qué puerto **interno** del contenedor manda el tráfico |

Requisitos: el stack de Traefik corriendo y la red creada:

```bash
docker network create proxy
```

## Modo sin Traefik (acceso directo por IP:puerto)

En `docker-compose.yml`:

1. Borrar el bloque `labels:` y la lista `networks: [proxy]` del servicio.
2. Borrar el bloque `networks:` del final (la red `proxy`).
3. Descomentar:

```yaml
    ports:
      - "8095:80"      # HTTP  -> http://<IP-del-host>:8095
      - "8096:443"     # HTTPS -> https://<IP-del-host>:8096 (cert autofirmado de la imagen)
    network_mode: bridge
```

`network_mode: bridge` y `networks:` son mutuamente excluyentes — por eso hay que
quitar el segundo.

Aplicar:

```bash
docker compose up -d --force-recreate
```

## Variables (`.env`)

| Variable | Default | Uso |
|---|---|---|
| `TZ`   | `America/Guatemala` | Zona horaria del contenedor / logs |
| `PUID` | `1000` | UID dueño de `config/` |
| `PGID` | `1000` | GID dueño de `config/` |

## Volúmenes

| Montaje | Motivo |
|---|---|
| `./config:/config` | Appdata de la imagen (LSIO). **Gitignored** |
| `./custom-www/index.html:/config/www/index.html:ro` | Página personalizada versionada (ver [[Pagina-personalizada]]) |
