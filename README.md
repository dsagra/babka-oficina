# Oficina virtual

Oficina en pixel art donde se ve trabajar a los agentes de IA (flujos de n8n) de Babka y la inmobiliaria.

Es un solo archivo (`index.html`). Se publica con GitHub Pages: Settings > Pages > Deploy from a branch > main / (root).

## Modo en vivo (n8n)

La página consulta `http://localhost:5678/webhook/oficina-eventos` cada 5 segundos. Si responde, muestra los eventos reales; si no, queda en modo demo.

En la carpeta `n8n/` están los flujos para importar:

- `oficina-eventos.json`: recibe eventos (POST /webhook/oficina-evento) y los devuelve a la oficina (GET /webhook/oficina-eventos).
- `oficina-prueba.json`: manda un evento de prueba de Tomi.

Cada agente avisa con un POST a `/webhook/oficina-evento` con `{"agente":"tomi","estado":"listo|trabajando","texto":"..."}`. Agentes: mica, tomi, juli, nico, sofi.
