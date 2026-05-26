# GearBuddy
# GearBuddy — CRM & ERP Multi-Tenant para Talleres Automotrices

**GearBuddy** es un sistema SaaS (Software as a Service) diseñado específicamente para optimizar la gestión operativa, comercial y financiera de talleres mecánicos. La plataforma permite a múltiples talleres administrar de forma completamente aislada e independiente sus clientes, vehículos, órdenes de trabajo, presupuestos digitales e inventario de gastos internos.

*Nota de Propiedad Intelectual: Al ser un producto comercial activo en producción, el código fuente se mantiene en un repositorio privado para proteger la propiedad intelectual y los datos de nuestros clientes. Este repositorio sirve como bitácora de arquitectura y diseño de ingeniería.*

---

## Stack Tecnológico & Arquitectura

El sistema fue diseñado bajo una arquitectura robusta, escalable y de alta disponibilidad, pensada para soportar entornos de producción reales:

* **Backend:** Django 6.0.2 (Python 3.12)
* **Base de Datos:** PostgreSQL (Aislamiento de esquemas relacionales)
* **Servidor de Aplicaciones:** Gunicorn
* **Servidor Web & Proxy Inverso:** Nginx (Manejo de terminación SSL, Rate Limiting y Server Blocks)
* **Infraestructura:** DigitalOcean Droplet
* **Seguridad:** SSL/TLS vía Certbot (Let's Encrypt)
* **Librerías Clave:** `xhtml2pdf` / (Generación de PDFs), `Jazzmin`  , `python-telegram-bot`

---

## Desafíos Técnicos Resueltos (Ingeniería de Software)

### 1. Aislamiento de Datos Seguro (Multi-Tenancy)
Para evitar que un taller tenga acceso a los datos de otro, se implementó un sistema de filtrado a nivel de base de datos a través de Mixins personalizados (`MultiTenantAdminMixin`). 
* Cada consulta (`QuerySet`) realizada en el sistema intercepta al usuario logueado, identifica su `PerfilTaller` y restringe los resultados de Clientes, Vehículos y Órdenes únicamente a los pertenecientes a su organización.

### 2. Privacidad Financiera Basada en Roles (RBAC)
Uno de los requerimientos críticos del negocio fue restringir el acceso a la información sensible (ganancias e inventario de costos). Se sobrescribieron los métodos nativos del Django Admin para lograr un comportamiento dinámico:
* **Dueño/Administrador (`DUEÑO_TOTAL`):** Acceso completo al Dashboard financiero, visualización de métricas y módulo de gastos.
* **Técnico Mecánico (`MECANICO`):** Interfaz limpia y operativa. Tienen visibilidad de la barra lateral para consultar datos técnicos de clientes o vehículos, pero el sistema restringe a nivel de servidor la visualización de columnas de ganancia en las listas y oculta por completo el módulo de inventario.
---

## Módulos del Sistema

1.  **Panel de Control Inteligente:** Resumen analítico de ganancias mensuales, flujo de vehículos ingresados y cantidad de órdenes pendientes (filtrado dinámicamente según el rol).
2.  **Módulo de Clientes y Flotas:** Registro con validación de campos obligatorios e identificación flexible de NIT (manejando fallbacks para Consumidor Final / `C/F`).
3.  **Historial Clínico por Vehículo:** Vinculación multi-vehículo por cliente, control de kilometraje, alertas automatizadas de próximos servicios basados en frecuencias configurables.
4.  **Órdenes de Trabajo por Fases:** Flujo dinámico del estado del vehículo (Recepción ➡️ Diagnóstico ➡️ Reparación ➡️ Prueba ➡️ Lavado ➡️ Cobro ➡️ Entregado).
5.  **Presupuestos Digitales:** desglose de repuestos, mano de obra, anticipos y áreas legales para firmas de aceptación.
6.  **Inventario de Gastos Internos:** Módulo exclusivo para administradores enfocado en el registro detallado de egresos (fechas, cantidades y costos) para auditoría interna del taller.

---

## Capturas de Pantalla & Demostración Visual

<img width="446" height="1216" alt="Screenshot 2026-05-11 at 19-41-16 Seleccione orden trabajo a modificar GearBuddy" src="https://github.com/user-attachments/assets/223ac96a-1d18-4448-b9c7-fd33231d8ae4" />
<img width="446" height="1455" alt="Screenshot 2026-05-11 at 19-40-02 Panel de monitoreo GearBuddy" src="https://github.com/user-attachments/assets/153fe00a-2cb8-40d9-a8b8-296a4e8437ec" />
<img width="1366" height="793" alt="Screenshot 2026-05-11 at 19-32-01 Añadir cliente GearBuddy" src="https://github.com/user-attachments/assets/f4f65c8c-8d58-474d-b063-79f9fd337133" />
<img width="1366" height="790" alt="Screenshot 2026-05-11 at 19-28-21 Panel de monitoreo GearBuddy" src="https://github.com/user-attachments/assets/5d81f56c-0d5a-4eea-9664-ad4a74bff377" />


---

## Automatización y DevOps (Estrategia de Respaldos)
Para garantizar la resiliencia de los datos del negocio ante desastres, el servidor cuenta con una tarea programada (`cronjob`) un script Bash. Este realiza un volcado de la base de datos PostgreSQL, empaqueta el archivo con estampas de tiempo y purga automáticamente los respaldos con más de 7 días de antigüedad para optimizar el almacenamiento del droplet.
