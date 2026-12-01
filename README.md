join livin DEMO! : https://datatech800.github.io/val-sugar/
#  Sugar Nails & Valyria Nails — Landing Page Dual (MVP v1.0)

Prototipo funcional (MVP) de la landing page dual desarrollada por **Stroitel Digital** para **Sugar Nails** y **Valyria Nails**, dos marcas independientes de diseño de uñas que operan en un mismo espacio en **Mar del Plata, Argentina**.

El objetivo de esta primera versión es validar la arquitectura visual, la experiencia de usuario (*Mobile-First*) y la identidad de cada marca antes de migrar el proyecto al stack de producción.

---

##  Características Principales del MVP

* **Selector Dual Interactivo (`50/50`):** Pantalla de inicio a pantalla completa (apilada en *mobile* y dividida en *desktop*) que permite a cada clienta elegir con qué marca desea atenderse sin distracciones.
* **Identidad Visual Dinámica por Marca:**
  * **Sugar Nails:** Estética luminosa, limpia y fresca con paleta clara y acentos en rojo *cherry*.
  * **Valyria Nails:** Estética oscura, elegante y sobria con fondo carbón profundo (`#141417`), bordes contrastantes, efectos *hover* marcados y tipografía **Cinzel**.
* **Navegación Fluida y *Responsive*:**
  * *Header sticky* con selector rápido para alternar entre ambas marcas o volver al inicio.
  * Menú hamburguesa animado en dispositivos móviles.
* **Secciones Integradas por Marca:**
  * **Hero Carrusel:** Presentación visual con soporte táctil (*swipe*).
  * **Carta de Servicios:** Detalle de servicios principales (**Semi**, **Capping** y **Esculpidas**) con precios expresados en pesos (`$`).
  * **Galería de Trabajos Recientes:** Grilla visual responsiva con respaldo automático de imágenes.
  * **Ubicación y Contacto:** Información del salón en **Córdoba 2349, Mar del Plata, Argentina**, enlaces a redes sociales y botón flotante de WhatsApp.

---

##  Stack Tecnológico

### Versión Actual (MVP / Maqueta Interactiva)
* **HTML5 Semántico** (archivo único autocontenido `index.html`)
* **Tailwind CSS** (vía CDN) + CSS personalizado para transiciones y estados
* **JavaScript (Vanilla)** para el enrutamiento dinámico de vistas, carrusel táctil y controles de interfaz
* **Google Fonts** (`Cinzel` e `Inter` / fuentes complementarias)

### Roadmap a Producción (Próxima Fase)
* **Framework:** Astro + TypeScript
* **Estilos:** Tailwind CSS
* **SEO Local:** Implementación de datos estructurados (`Schema.org / NailSalon`) y optimización para Google Business Profile
* **Despliegue:** GitHub $\rightarrow$ Cloudflare Workers / Pages

---

##  Cómo probar el proyecto localmente

Al tratarse de un MVP autocontenido en un solo archivo, no requiere instalación de dependencias ni compilación previa:

1. Cloná este repositorio:
   ```bash
   git clone https://github.com/tu-usuario/tu-repositorio.git
   ```
2. Abrí el archivo `index.html` directamente en tu navegador web preferido (Chrome, Edge, Safari, Firefox) o levantalo con una extensión como *Live Server* en VS Code.

---

##  Estructura del Repositorio

```text
├── index.html      # Maqueta interactiva completa (Sugar Nails & Valyria Nails)
└── README.md       # Documentación del MVP
```

---

##  Próximos Pasos

- [ ] Cargar fotografías reales en alta resolución de los trabajos y logos oficiales de ambas marcas.
- [ ] Configurar enlaces directos a WhatsApp Business con mensajes prearmados por servicio y marca.
- [ ] Migrar la maqueta a arquitectura modular en **Astro + Tailwind CSS + TypeScript**.
- [ ] Configurar dominio personalizado y despliegue continuo en **Cloudflare**.
- [ ] Implementar etiquetas de SEO Local y vinculación con fichas de Google Maps.

---

Desarrollado por **Stroitel Digital** 