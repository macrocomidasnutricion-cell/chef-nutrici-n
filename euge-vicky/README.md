# Euge & Vicky — Landing Page

## Cómo publicar en Netlify (5 pasos)

### 1. Crear cuenta gratuita en GitHub
Ve a https://github.com y creá una cuenta si no tenés.

### 2. Crear un repositorio nuevo
- Entrá a https://github.com/new
- Nombre: `euge-vicky-landing`
- Dejalo en "Public"
- Hacé clic en "Create repository"

### 3. Subir los archivos
En la página del repositorio recién creado:
- Hacé clic en "uploading an existing file"
- Arrastrá TODA la carpeta `euge-vicky` (o su contenido)
- Escribí "Primera versión" como mensaje
- Hacé clic en "Commit changes"

### 4. Publicar en Netlify
- Ve a https://app.netlify.com y creá cuenta con tu cuenta de GitHub
- Hacé clic en "Add new site" → "Import an existing project"
- Elegí GitHub → seleccioná el repositorio `euge-vicky-landing`
- Dejá todo por defecto y hacé clic en "Deploy site"
- En unos segundos vas a tener una URL pública (ej: `random-name.netlify.app`)

### 5. Activar el panel de edición (Netlify CMS)
- En el panel de Netlify, ve a **Site configuration** → **Identity** → "Enable Identity"
- Luego ve a **Identity** → **Services** → "Enable Git Gateway"
- Para invitar editores: **Identity** → "Invite users" → poné el email

---

## Cómo editar el contenido sin código

Una vez publicado, entrá a:
```
https://TU-SITIO.netlify.app/admin/
```

Ahí vas a ver un panel con todo el contenido editable:
- **Sección Hero** — el texto principal de inicio
- **Nosotras** — bio de Euge y Vicky
- **Planes y precios** — nombres, precios, features de cada plan
- **Preguntas frecuentes** — agregar, editar o borrar preguntas
- **Contacto** — WhatsApp, Instagram, email, textos del CTA final

Cada vez que guardás un cambio, el sitio se actualiza automáticamente en minutos.

---

## Estructura de archivos

```
euge-vicky/
├── index.html          ← La landing page
├── netlify.toml        ← Configuración de Netlify
├── admin/
│   ├── index.html      ← Panel de edición
│   └── config.yml      ← Qué campos son editables
└── data/
    ├── hero.json       ← Textos del hero
    ├── nosotras.json   ← Bio del equipo
    ├── planes.json     ← Planes y precios
    ├── faq.json        ← Preguntas frecuentes
    └── contacto.json   ← Datos de contacto
```

---

## Cambiar el dominio

En Netlify podés:
- Usar un subdominio gratis: `eugyvicky.netlify.app`
- Conectar tu propio dominio (ej: `eugyvicky.com`) desde **Domain management**
