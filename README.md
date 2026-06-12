# ♥ 1000 formas de decir Te Amo

Página web que genera 1000 maneras de decir "te amo" en 20 idiomas del mundo, con reproductor de voz tipo Google Translate en cada frase.

## Demo en vivo

Una vez desplegada, tu URL será: `https://TU-USUARIO.github.io/te-amo-1000/`

---

## Cómo hacer deploy en GitHub Pages

### Paso 1 — Crea el repositorio

1. Ve a [github.com/new](https://github.com/new)
2. Nombre del repo: `te-amo-1000`
3. Visibility: **Public** (requerido para GitHub Pages gratis)
4. Haz clic en **Create repository**

### Paso 2 — Sube los archivos

**Opción A — Desde la interfaz web (más fácil):**
1. En tu nuevo repo, haz clic en **"uploading an existing file"**
2. Arrastra `index.html` y `_config.yml`
3. Escribe un commit message: `primer commit`
4. Haz clic en **Commit changes**

**Opción B — Desde terminal:**
```bash
git init
git add .
git commit -m "primer commit"
git branch -M main
git remote add origin https://github.com/TU-USUARIO/te-amo-1000.git
git push -u origin main
```

### Paso 3 — Activa GitHub Pages

1. En tu repo, ve a **Settings** → **Pages** (menú izquierdo)
2. En "Source" selecciona **Deploy from a branch**
3. Branch: **main** / Folder: **/ (root)**
4. Haz clic en **Save**
5. Espera ~2 minutos y tu sitio estará en `https://TU-USUARIO.github.io/te-amo-1000/`

---

## Cómo funciona

| Característica | Detalle |
|---|---|
| Generación de frases | API de Anthropic (Claude Sonnet) — se genera en vivo al cargar |
| Reproductor de voz | Web Speech API del navegador (gratis, sin APIs externas) |
| Idiomas | 20 idiomas: español, inglés, francés, italiano, japonés, árabe, ruso y más |
| Estilos | Poético, cotidiano, intenso, tierno, curioso |
| Filtros | Búsqueda por texto + filtro por idioma y estilo |

## Notas importantes

- La **API de Anthropic** se llama directamente desde el navegador. El archivo `index.html` ya está configurado para esto — no necesitas backend.
- La generación toma ~2–4 minutos la primera vez (son 34 lotes de frases).
- Los navegadores modernos (Chrome, Edge, Safari) tienen las mejores voces para la Web Speech API.
- En Firefox algunas voces pueden sonar diferente o no estar disponibles para todos los idiomas.

## Estructura del proyecto

```
te-amo-1000/
├── index.html      ← toda la app en un solo archivo
├── _config.yml     ← configuración mínima de GitHub Pages
└── README.md       ← este archivo
```

---

Hecho con ♥