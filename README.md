# zeissgonzalo.com

Personal site of **Gonzalo Zeiss** — game developer specialized in Virtual Production, ICVFX and AR/VR. Based in Bariloche, Argentina.

Live: <https://zeissgonzalo.com>

## Stack

- HTML + CSS vanilla. No build step, no JS framework.
- Google Fonts: Fraunces · Inter Tight · JetBrains Mono.
- Served via `nginx:alpine` behind Traefik with Let's Encrypt.

## Structure

```
index.html              single-page site
assets/                 images (webp, jpg, png)
docker-compose.yml      reference stack (nginx + Traefik labels)
```

## Local preview

Open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then visit http://localhost:8080
```

## Sections

- Hero
- RARO (case study, AR app for Ancient Rome)
- Virtual Production & ICVFX (services)
- Selected work (Dunkel, Kiub, Graphics engine, Hand tracking)
- Stack & skills
- Contact

## Credits

- Design & build: [Cristian Biondi](https://cristianbiondi.com)
- Method: Eskailet (rapid editorial-grade static sites)

## License

Code: MIT. Content and images: © Gonzalo Zeiss, all rights reserved.
