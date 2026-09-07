<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/librespeed.svg" alt="LibreSpeed" width="120">
</p>

<h1 align="center">libre-speed — Homelab</h1>

<p align="center">
  <a href="https://github.com/librespeed/speedtest">LibreSpeed</a> con una página
  personalizada estilo Ookla.<br>
  Test de velocidad hacia el propio homelab (no hacia internet).
</p>

---

- **Imagen**: [`linuxserver/librespeed`](https://docs.linuxserver.io/images/docker-librespeed) (nginx + PHP)
- **Repo**: [`alecmmobile/libre-speed`](https://github.com/alecmmobile/libre-speed)
- **URL**: `https://speedtest.pc.lab` (vía Traefik)

## Qué tiene la página personalizada

| Elemento | Detalle |
|---|---|
| Velocímetro | `<canvas>` con arco de 270°, aguja, glow, escala raíz hasta 1200 Mbit/s |
| Tarjetas | Ping · Jitter · Descarga · Subida, la fase activa se resalta |
| ISP / IP | `getIp_ispInfo` de LibreSpeed; IPs privadas se muestran como "Red local" |
| Fecha / hora | Reloj en vivo, se congela al terminar la prueba |
| Guardar captura | Botón que exporta la vista a PNG con html2canvas |

## Índice

| Página | Contenido |
|---|---|
| [[Pagina-personalizada]] | Cómo se hizo la página y dónde se coloca |
| [[Docker-Compose]] | Labels de Traefik y modo sin Traefik |

## Quickstart

```bash
git clone https://github.com/alecmmobile/libre-speed.git
cd libre-speed
cp .env.example .env
docker network create proxy   # si no existe
docker compose up -d
```
