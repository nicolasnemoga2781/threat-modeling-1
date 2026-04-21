# CAPTCHA Threat Model — Infrastructure Node Map v3.2

Un mapa interactivo 3D avanzado para modelado de amenazas en sistemas de acceso con reCAPTCHA. Incluye integración con API de CVE para identificar vulnerabilidades críticas y vectores de amenaza adicionales.

## Características
- **Mapa 3D Interactivo**: Rotación, zoom y navegación en 3D con colores blanco/negro.
- **Modo Threat Model**: Activa rutas de ataque en rojo, kill chain MITRE ATT&CK.
- **Integración CVE**: Consulta automática de vulnerabilidades críticas en componentes clave (reCAPTCHA, Three.js, JWT, API).
- **Vectores de Amenaza**: Genera rutas adicionales basadas en CVEs encontradas.
- **Optimizado para Expertos**: Detalles técnicos, métricas en tiempo real.

## Cómo Usar
1. Abre `index.html` en un navegador moderno.
2. Arrastra para rotar, scroll para zoom, click en nodos para inspeccionar.
3. Haz click en "ACTIVATE THREAT MODEL" para ver amenazas.
4. Los nodos con CVEs críticas se resaltan en rojo.

## Despliegue en GitHub Pages
1. Crea un repositorio público en GitHub (e.g., `tu-usuario/threat-modeling-1`).
2. Sube los archivos `index.html` y `README.md`.
3. Ve a Settings > Pages > Source: Deploy from a branch > Branch: main > Save.
4. Tu sitio estará en `https://tu-usuario.github.io/threat-modeling-1/`.

## Requisitos
- Navegador con soporte para WebGL y fetch API.
- Conexión a internet para cargar Three.js y consultar CVEs.

## Notas
- La API de CVE es de NVD (nist.gov), gratuita y sin autenticación.
- Vectores de amenaza se generan dinámicamente basados en CVEs con score >= 7.0.