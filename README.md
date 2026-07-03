# Nemeles 🚀

**Developer Backend Java + Spring Boot | REST APIs | Frontend Web | Inventory Systems**

Desarrollador independiente enfocado en **soluciones escalables** con Java, Spring Boot y frontend moderno. Especializado en APIs REST, bases de datos SQL, y aplicaciones de escritorio multiplataforma.

---

## 📌 Proyectos destacados

### 1. **NemelesInv** — Panel de inventario multicanal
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

### 2. **Invitación de boda** — Landing interactivo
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

### 3. **Sistema de Inventario API** — Backend Spring Boot
![GitHub](https://img.shields.io/badge/Repo-NemelesUrek%2Finventario--api-blue?logo=github)
![Live](https://img.shields.io/badge/Live-Render-informational)

**Sistema de inventario completo desplegado en producción** *(demo con login: `admin` / `admin123`)*:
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
| HTML5, CSS3, JS | Java 17, Spring Boot | H2, PostgreSQL | Docker, GitHub Actions | Git, Maven |
| Bootstrap 5 | Spring Security, JPA | SQLite | Render, Linux | VS Code, IntelliJ IDEA |
| Responsive Design | REST APIs, RBAC | Migrations | CI/CD | Postman, Swagger |

---

## 💼 Sobre mí

- 🎓 Experiencia: Backend Java/Spring Boot, APIs REST, Bases de datos SQL
- 🌐 Multilingüe: JavaScript, HTML/CSS, SQL, Bash
- 🚀 Mentalidad: Código limpio, testing, documentación, seguridad first
- 📍 Ubicación: México
- ✉️ Contacto: [LinkedIn](https://www.linkedin.com/in/emuiser-ponce-mayorga-252991137/)

---

## 📈 Últimas actualizaciones

- **Jul 2026:** App de escritorio de Windows con instalador propio (Inno Setup + bandeja + splash) y **vistas por rol** en la interfaz — todo en vivo en la demo
- **Jul 2026:** Login con roles y endurecimiento de seguridad fusionados a `main` (la demo ahora pide sesión)
- **Jun 2026:** Landing de invitación de boda en vivo + panel de inventario multicanal
- **Jun 2026:** API de inventario en producción con seguridad verificada

---

**¿Necesitas una solución personalizada?**  
Disponible para:
- ✅ Desarrollo de APIs REST en Spring Boot
- ✅ Dashboards web interactivos
- ✅ Sistemas de inventario / gestión
- ✅ Landing pages responsivas
- ✅ Auditoría de seguridad en aplicaciones

💌 **Contacto:** emuiser1@gmail.com

---

**Licencia:** MIT | **Últimas actualizaciones:** julio 2026
