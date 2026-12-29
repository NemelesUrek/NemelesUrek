# Nemeles 🚀

**Developer Backend Java + Spring Boot | REST APIs | Distributed & Game Systems | Frontend Web | Impresión 3D y corte láser**

Desarrollador independiente enfocado en **arquitectura escalable y entrega rápida** con Java, Spring Boot, sistemas modulares y frontend moderno. También trabajo en el taller familiar de productos personalizados en impresión 3D y corte láser, y construyo herramientas web para ese oficio.

---

## 📌 Proyectos destacados

### 1. **Bahía Negra RP (NemelesRP)** — Plataforma GTA-RP crossplay sin mods *(Pre-Beta Privada)*
![GitHub](https://img.shields.io/badge/Showcase-NemelesUrek%2Fnemeles--rp--showcase-D6126E?logo=github)
![Stack](https://img.shields.io/badge/Java%2021-PaperMC%201.21.11-5E288C)
![Crossplay](https://img.shields.io/badge/Crossplay-Java%20%2B%20Bedrock%20%2F%20Switch-00D4FF)
![Status](https://img.shields.io/badge/Closed--Source-Architecture%20Showcase-222230)

<p align="center">
  <a href="https://github.com/NemelesUrek/nemeles-rp-showcase">
    <img src="https://raw.githubusercontent.com/NemelesUrek/nemeles-rp-showcase/main/assets/showcase/banner.png" alt="Bahía Negra RP — NemelesRP Banner" width="100%" />
  </a>
</p>

**Motor de rol estilo GTA en Minecraft con paridad real PC Java, Bedrock, móvil y consolas — 0 MB de mods de cliente:**
- 🧩 **39 módulos Maven · 697 archivos Java · ~79k LOC · 66 plugins integrados** bajo arquitectura *ports-and-adapters*
- 📸 **Cámara Real 3D sin mods:** motor raytracer de vóxeles propio en Java que renderiza día/atardecer/noche, interiores, agua translúcida y selfies 3D directo a mapas vanilla (`FILLED_MAP`)
- 📱 **Smartphone crossplay propietario:** mensajería, noticias, despacho de servicios, GPS con faro vertical (0 entidades) y UI adaptada a ratón, táctil y mando
- 🧊 **42 props 3D animados** sincronizados Java + Bedrock dentro del presupuesto estricto de Nintendo Switch (**7.75 MiB ZIP / 19.25 MiB RAW**)
- 🔒 **Economía dual atómica, justicia, vehículos, carreras y ciudad viva con FSM** *(repo 100% sin código fuente: solo arquitectura, 6 ADRs, roadmap de QA y renders con marca de agua)*

**Tech:** Java 21 / 17, PaperMC 1.21.11, Maven, SQLite/HikariCP, Geyser/Floodgate, Raytracing 3D, JUnit 5, GitHub Actions

🔗 **Showcase técnico y galería:** https://github.com/NemelesUrek/nemeles-rp-showcase

---

### 2. **Generador de nombres para corte láser** — herramienta gratuita para talleres
![GitHub](https://img.shields.io/badge/Repo-NemelesUrek%2Fgenerador--nombres--laser-blue?logo=github)
![Live](https://img.shields.io/badge/Live-GitHub%20Pages-brightgreen)

**Genera nombres en SVG listos para cortar en MDF, acrílico y madera, directo en el navegador:**
- ✍️ Fuentes cursivas reales (Great Vibes, Pacifico, Dancing Script, Satisfy) con vista previa en vivo
- 📏 Tamaño real en milímetros con presets de esfera, letrero y nombre grande
- 💲 Precio estimado por cantidad de piezas
- 📲 Pedido por WhatsApp con el mensaje ya redactado
- 📤 Botones para compartir la herramienta con otros talleres

**Tech:** HTML5, CSS3, JavaScript (Vanilla, un solo archivo), Google Fonts, SVG

🔗 **Demo en vivo:** https://nemelesurek.github.io/generador-nombres-laser/
🔗 **Repo:** https://github.com/NemelesUrek/generador-nombres-laser

Si te sirve en tu taller, apóyame con una ⭐ en el repo y sigue nuestra página de Facebook [3Dx77](https://www.facebook.com/3Dx77print), donde subimos productos personalizados en impresión 3D y corte láser.

---

### 3. **NemelesInv** — Panel de inventario multicanal
![GitHub](https://img.shields.io/badge/Repo-NemelesUrek%2Fnemelesinv--demo-blue?logo=github)
![Live](https://img.shields.io/badge/Live-GitHub%20Pages-brightgreen)

**Landing page + Dashboard de inventario en vivo:**
- 📊 Panel de control con KPIs, gráficos, tablas dinámicas
- 💳 Módulo de facturación (comprobantes reales, descarga PDF)
- 👥 Login con roles (admin/gerente/almacén/ventas)
- 💱 Multi-moneda en vivo (MXN/USD/EUR/COP/GBP)
- 🌗 Modo claro/oscuro
- 📱 100% responsivo

**Tech:** HTML5, CSS3, JavaScript (Vanilla, sin librerías externas), gráficos propios, LocalStorage

🔗 **Demo en vivo:** https://nemelesurek.github.io/nemelesinv-demo/

---

### 4. **Invitación de boda** — Landing interactivo
![GitHub](https://img.shields.io/badge/Repo-NemelesUrek%2Finvitacion--boda--demo-blue?logo=github)
![Live](https://img.shields.io/badge/Live-GitHub%20Pages-brightgreen)

**Sitio completo de invitación de boda (archivo único, sin dependencias externas):**
- 🎨 4 paletas intercambiables en vivo (Salvia, Blush, Marino, Mocha)
- ⏳ Contador regresivo al día de la boda
- 📝 Formulario RSVP interactivo
- 6️⃣ Secciones: Invitación, Historia, Código de etiqueta, Confirmación, Itinerario, Información
- 🌗 Modo claro/oscuro persistente
- 📱 Responsive, SVG/CSS puro

**Tech:** HTML5, CSS3, JavaScript (Vanilla), Google Fonts

🔗 **Demo en vivo:** https://nemelesurek.github.io/invitacion-boda-demo/

---

### 5. **Sistema de Inventario API** — Backend Spring Boot
![GitHub](https://img.shields.io/badge/Repo-NemelesUrek%2Finventario--api-blue?logo=github)
![Live](https://img.shields.io/badge/Live-Render-informational)

**Sistema de inventario completo desplegado en producción**:
- 🔌 API REST completamente documentada (Swagger UI)
- 📦 CRUD de productos (con **foto y código de barras**), proveedores, stock y movimientos con **comprobante PDF**
- 🔐 Login de sesión con **roles (RBAC)** y anti fuerza bruta; **cada rol ve solo sus vistas** (almacén trabaja sin ver precios) — endurecido con pruebas de seguridad propias, en vivo en la demo
- 📷 **Escáner de códigos** con lector USB o con la **cámara del teléfono** (HTTPS local + QR, offline)
- 🖥️ **App de escritorio para Windows**: instalador propio (Inno Setup), ventana nativa, bandeja del sistema y splash — mismo backend, JRE embebido
- 🗄️ Base de datos SQL con JPA/Hibernate (H2 en la demo; portable a PostgreSQL/MySQL)
- ✅ Tests de integración (MockMvc) en **CI/CD con GitHub Actions** + despliegue en Render
- 🧾 Facturación electrónica CFDI 4.0 (México) — rama `feature/efactura`, en desarrollo

**Tech:** Java 17, Spring Boot 3.x (Web, Security, JPA), SQL, Maven, Docker, GitHub Actions, jpackage + Inno Setup

🔗 **Repo:** https://github.com/NemelesUrek/inventario-api
🔗 **API en vivo:** https://inventario-api-h6b3.onrender.com/swagger-ui/index.html *(plan gratuito: el primer arranque tarda ~30-50 s)*

---

## 🛠️ Stack tecnológico

| Frontend | Backend | Base de datos | DevOps | Herramientas |
|----------|---------|---------------|--------|--------------|
| HTML5, CSS3, JS | Java 17/21, Spring Boot | H2, PostgreSQL | Docker, GitHub Actions | Git, Maven |
| Bootstrap 5 | PaperMC, Geyser/Floodgate | SQLite (WAL) | Render, Linux | VS Code, IntelliJ IDEA |
| Responsive Design | REST APIs, RBAC, Raytracing 3D | Migrations | CI/CD, JUnit 5 | Postman, Swagger |

**Taller:** impresión 3D (PLA, ABS, resina), corte y grabado láser (MDF, madera, acrílico), diseño de archivos SVG para corte.

---

## 💼 Sobre mí

- 🎓 Experiencia: Backend Java/Spring Boot, arquitectura modular, APIs REST, bases de datos SQL y sistemas crossplay
- 🌐 Multilingüe: JavaScript, HTML/CSS, SQL, Python, Bash
- 🚀 Mentalidad: Código limpio, testing, documentación, seguridad first
- 📍 Ubicación: Jilotepec, México
- ✉️ Contacto: [LinkedIn](https://www.linkedin.com/in/emuiser-ponce-mayorga-252991137/)
- 📘 Facebook: [3Dx77](https://www.facebook.com/3Dx77print) — productos personalizados en 3D y láser

---

## 📈 Últimas actualizaciones

- **Dic 2026 (finales):** **Bahía Negra RP** alcanza **39 módulos / 66 plugins / ~79k LOC Java**, cámara 3D raytracer sin mods, 42 props 3D animados y showcase visual actualizado (código de producción 100% privado)
- **Dic 2026:** Generador de nombres para corte láser publicado, herramienta gratuita para talleres con demo en vivo
- **Jul 2026:** App de escritorio de Windows con instalador propio (Inno Setup + bandeja + splash) y **vistas por rol** en la interfaz — todo en vivo en la demo
- **Jul 2026:** Login con roles y endurecimiento de seguridad fusionados a `main` (la demo ahora pide sesión)
- **Jun 2026:** Landing de invitación de boda en vivo + panel de inventario multicanal
- **Jun 2026:** API de inventario en producción con seguridad verificada

---

**¿Necesitas una solución personalizada o un servidor/integración de Minecraft?**
Disponible para:
- ✅ **Plugins a medida (PaperMC/Java)**, economías anti-dupes e integraciones (Discord, voz, APIs)
- ✅ **Crossplay real Java + Bedrock + Switch** (UI unificada, packs optimizados, modelos 3D animados)
- ✅ **Auditorías técnicas y de seguridad** (dupes, permisos, rendimiento e integridad de BD)
- ✅ Desarrollo de APIs REST en Spring Boot y arquitectura backend Java
- ✅ Dashboards web interactivos y sistemas de inventario / gestión
- ✅ Landing pages responsivas y herramientas web para talleres 3D/láser

🔗 **Catálogo de servicios (EN/ES):** https://github.com/NemelesUrek/nemeles-rp-showcase/blob/main/docs/SERVICES.md  
💌 **Contacto:** emuiser1@gmail.com

---

**Licencia:** MIT *(repos web/herramientas)* · **Showcase Bahía Negra RP:** Todos los derechos reservados | **Últimas actualizaciones:** diciembre 2026
