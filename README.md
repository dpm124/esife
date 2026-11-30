# 🖥️ ESI-FE: Frontend SPA para Plataforma de Venta de Entradas

[![Angular](https://img.shields.io/badge/Angular-21-DD0031.svg)](https://angular.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg)](https://www.typescriptlang.org/)
[![SSR](https://img.shields.io/badge/SSR-Express%20%26%20Node-green.svg)](https://angular.dev/guide/ssr)
[![Stripe](https://img.shields.io/badge/Checkout-Stripe.js-635BFF.svg)](https://stripe.com/)
[![Tests](https://img.shields.io/badge/tests-Vitest-yellow.svg)](https://vitest.dev/)

Aplicación web Single Page Application (SPA) para la **plataforma distribuida de venta de entradas para espectáculos**, desarrollada colaborativamente en la Escuela Superior de Informática (UCLM).

Construida con la última versión de **Angular 21**, incorpora Server-Side Rendering (**SSR**), sistema de **cola virtual de espera** para alta demanda y pasarela de checkout integrada con **Stripe Elements**.

---

## 🌐 Ecosistema de la Plataforma

Este frontend se comunica con dos microservicios backend independientes:

* 🖥️ **Frontend SPA:** [dpm124/esife](https://github.com/dpm124/esife) *(este repositorio)*.
* 👤 **Microservicio de Usuarios:** [dpm124/esiusuarios](https://github.com/dpm124/esiusuarios) (Spring Boot 3 + Spring Security + OWASP).
* 🎟️ **Microservicio de Entradas:** [dpm124/esientradas](https://github.com/dpm124/esientradas) (Spring Boot 3 + MySQL + Stripe API & Webhooks).

---

## 🚀 Funcionalidades y Vistas Principales

* **🧭 Catálogo de Espectáculos (`/espectaculos`):** Visualización reactiva de eventos disponibles, agrupación por fechas y consulta de disponibilidad de localidades.
* **⏳ Sala de Espera Virtual (`/cola`):** Mecanismo de cola de espera para mitigar picos de concurrencia y regular el flujo de usuarios hacia la pasarela de compra.
* **💳 Pasarela de Pago Integrada (`/pago`):** Integración nativa con **Stripe Elements** (`@stripe/stripe-js`) para pago seguro con tarjeta sin almacenar datos bancarios en cliente.
* **🔐 Autenticación y Gestión de Cuentas (`/login`, `/perfil`):**
  * Acceso seguro y visualización reactiva de visibilidad de contraseñas.
  * Flujo de recuperación y reseteo de credenciales mediante token enviado por correo electrónico (`/recuperar`, `/reset-password`).
  * Cancelación y edición de cuenta con confirmación modal.

---

## 🛠️ Stack Tecnológico

* **Framework:** Angular 21 (Componentes standalone y arquitectura reactiva moderna)
* **Lenguaje:** TypeScript 5.9
* **Server-Side Rendering (SSR):** `@angular/ssr` sobre servidor Express
* **Pasarela de Pago:** `@stripe/stripe-js`
* **Testing:** Suite de pruebas unitarias configurada con **Vitest**

---

## ⚙️ Puesta en Marcha

### Prerrequisitos

* Node.js (v20 o superior recomendado)
* npm (v10 o superior)

### Instalación y Ejecución

```bash
# 1. Instalar dependencias
npm install

# 2. Iniciar servidor de desarrollo local (puerto 4200)
npm start
```

La aplicación estará disponible en `http://localhost:4200/`.

### Ejecutar Pruebas Unitarias

```bash
npm test
```

### Compilar para Producción

```bash
npm run build
```
