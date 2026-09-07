# Página personalizada

## Idea

La imagen `linuxserver/librespeed` sirve, con nginx, el contenido de la carpeta
`/config/www/` dentro del contenedor. La página por defecto es
`/config/www/index.html` y es bastante plana.

La versión personalizada (`custom-www/index.html` en el repo) **reemplaza solo ese
archivo**, dejando intacto el resto que provee la imagen:

- `speedtest.js` — el motor de medición (API `Speedtest`)
- `backend/` — endpoints PHP (`garbage.php`, `empty.php`, `getIP.php`)
- `favicon.ico`, ejemplos, etc.

## Cómo funciona la página

Un único `index.html` autocontenido (CSS y JS en línea, sin build). Usa la **misma
API** que los ejemplos oficiales de LibreSpeed:

```js
var s = new Speedtest();
s.setParameter("telemetry_level", "basic");
s.setParameter("getIp_ispInfo", true);   // -> data.clientIp = "IP - ISP"

s.onupdate = function (data) {
  // data.testState : 1 = descarga, 2 = ping, 3 = subida
  // data.dlStatus / ulStatus / pingStatus / jitterStatus / clientIp
};
s.onend = function (aborted) { /* congelar UI + reloj */ };
```

Encima de eso, solo presentación:

| Parte | Implementación |
|---|---|
| Velocímetro | `<canvas>` redibujado con `requestAnimationFrame`: arco de fondo, arco de progreso con `shadowBlur` (glow), etiquetas de escala **por fuera** del anillo, aguja (triángulo rotado) + eje central |
| Escala | `amount = sqrt(mbps / 1200)` — reparte bien hasta gigabit |
| Animación | La aguja persigue el valor objetivo (`shown += (target - shown) * 0.12`) |
| ISP | Se parte `data.clientIp` por `" - "`; si el ISP dice `private/reserved/...` se muestra "Red local" |
| Reloj | `setInterval` de 1 s; en `onend` se congela con la hora de la prueba |
| Guardar captura | `html2canvas(document.body)` → `canvas.toBlob()` → `<a download>` temporal |

### Dependencias externas (CDN)

- **Google Fonts** (Inter) — `fonts.googleapis.com`
- **html2canvas 1.4.1** — `cdnjs.cloudflare.com`

Si el navegador que abre la página no tiene salida a internet, la tipografía cae a
la del sistema y el botón de captura avisa que la librería no cargó. El test en sí
**no** depende de internet (mide contra el contenedor).

## Dónde se coloca

**No** se edita nada dentro de `config/` (es appdata de la imagen, está en
`.gitignore` y se regenera). En su lugar, el archivo vive en el repo y se
**bind-montea** sobre el del contenedor, en `docker-compose.yml`:

```yaml
    volumes:
      - ./config:/config
      - ./custom-www/index.html:/config/www/index.html:ro
```

- `:ro` — el contenedor no puede escribirlo
- Montaje en vivo — editar `custom-www/index.html` y recargar el navegador con
  **Ctrl+Shift+R** (no hace falta `docker compose restart`)

## Volver a la página original

Comentar o quitar esa línea de `volumes:` y recrear el contenedor:

```bash
docker compose up -d --force-recreate
```

## ¿Se puede hostear en GitHub Pages?

Solo como maqueta estática. GitHub Pages sirve archivos estáticos y **no ejecuta
PHP**, así que `speedtest.js` no tendría backend (`garbage.php` / `empty.php` /
`getIP.php`) y la medición fallaría. Apuntar a un backend LibreSpeed remoto exigiría
exponerlo público con HTTPS + CORS. Para un test funcional, se queda en el
contenedor.
