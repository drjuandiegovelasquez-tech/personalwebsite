# Landing Page — Medicina Integrativa Pereira
## Instrucciones de despliegue para el programador

---

## Contenido del proyecto

```
proyecto-landing/
├── index.html          ← Página principal (archivo único, todo incluido)
├── imagenes/
│   ├── LEEME.txt       ← Lista de fotos necesarias
│   ├── foto-perfil.jpg         ← (pendiente — ver LEEME.txt)
│   └── foto-consultorio.jpg    ← (pendiente — ver LEEME.txt)
└── INSTRUCCIONES.md    ← Este archivo
```

---

## Tecnologías usadas

La página es **HTML estático puro**. No requiere build, Node.js, ni ningún framework.
Todas las dependencias se cargan por CDN:
- Tailwind CSS (CDN)
- Google Fonts — Manrope + Inter
- Material Symbols (Google Icons)

---

## Antes de publicar — 3 cosas obligatorias

### 1. Reemplazar la URL del formulario Typeform
Busca en `index.html` todas las ocurrencias de:
```
YOUR_TYPEFORM_URL
```
Y reemplázalas por el link real del formulario de Typeform.
Hay **5 botones** en la página que apuntan a esa URL.

### 2. Reemplazar las fotos del médico
Las imágenes del Dr. Velásquez son placeholders generados por IA.
Cuando tenga las fotos reales (ver `imagenes/LEEME.txt`):
- Sube `foto-perfil.jpg` y `foto-consultorio.jpg` al servidor
- En `index.html`, busca la sección **Bio Section** (comentario `<!-- Bio Section -->`)
  y reemplaza el `src` de la imagen con la ruta correcta
- En el **Hero**, reemplaza también el `src` del mosaico si se desea

### 3. Verificar el link de Instagram
En el footer hay un ícono de Instagram con `href="#"`.
Reemplázalo por la URL real del perfil de Instagram.

---

## Despliegue

Por ser HTML estático, funciona en **cualquier servidor web**.

### Opción A — Hosting compartido (cPanel, Hostinger, etc.)
1. Sube `index.html` a la carpeta `public_html/` o `www/`
2. Sube la carpeta `imagenes/` en la misma ubicación
3. Listo — accede desde el dominio configurado

### Opción B — Nginx
```nginx
server {
    listen 80;
    server_name tudominio.com;
    root /var/www/landing;
    index index.html;
}
```

### Opción C — Netlify / Vercel (más fácil)
1. Arrastra la carpeta `proyecto-landing/` al dashboard de Netlify
2. Asigna el dominio personalizado
3. Listo en 2 minutos

---

## Prueba local rápida

```bash
# Con Python (ya instalado en Mac/Linux)
python -m http.server 3000

# Luego abre: http://localhost:3000
```

---

## Contacto
Dr. Juan Diego Velásquez
Megacentro Pinares — Cra. 18 #12-75, Pereira. Torre Médica 1, Oficina 203
