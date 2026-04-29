# 🖥️ Arquitectura de mi Plataforma Raspberry Pi 5  
### Documentación Pública — Versión Resumida  
**Autor:** Dante Verdugo  
**Sitio Web:** https://arquitecturadesistemas.cl  

---

## 🚀 Introducción  
Esta documentación presenta una visión general de la arquitectura que diseñé para mi plataforma personal basada en **Raspberry Pi 5**.  
Su objetivo es mostrar la estructura lógica, los servicios principales y los principios de diseño que utilizo para operar mi entorno como un **mini data center personal**.

> Esta es una versión pública y segura.  
> No incluye configuraciones internas ni documentación operativa privada.

---

## 🎯 Objetivo de la Plataforma  
Diseñar y operar una infraestructura personal:

- Estable  
- Automatizada  
- Documentada  
- Modular  
- Segura  
- Con continuidad operativa  

Usada como:

- Laboratorio profesional  
- Entorno de pruebas  
- Servidor web  
- Plataforma de automatización  
- Base para proyectos futuros  

---

## 🧩 Arquitectura General (Resumen)

### **🔹 Capa 1 — Infraestructura Física**
- Raspberry Pi 5 (8 GB RAM)  
- NVMe M.2  
- Carcasa con ventilación activa  
- UPS doméstica  

### **🔹 Capa 2 — Sistema Operativo**
- Raspberry Pi OS (64 bits)  

### **🔹 Capa 3 — Contenedores**
- Docker  
- Docker Compose  

### **🔹 Capa 4 — Red y Exposición**
- Nginx (reverse proxy)  
- Cloudflare Tunnel  
- DNS administrado en Cloudflare  

### **🔹 Capa 5 — Servicios**
- Sitio web profesional  
- Monitoreo básico  
- Pi‑hole  
- WireGuard  
- Samba  
- Automatizaciones  

### **🔹 Capa 6 — Documentación**
- Documentación técnica privada  
- Documentación pública (este repositorio)  

---

## 🌐 Sitio Web Profesional  
Mi sitio web **https://arquitecturadesistemas.cl** está alojado directamente en la Raspberry Pi 5.

Tecnologías:

- **Astro**  
- **Nginx**  
- **Cloudflare Tunnel**  
- Certificados automáticos  
- Logs y métricas básicas  

---

## 🐳 Servicios Dockerizados (Resumen Público)

- Sitio web profesional  
- Pi‑hole  
- WireGuard  
- Samba  
- Monitoreo  
- Automatizaciones  
- Utilidades operativas  

Cada servicio se ejecuta en su propio contenedor, permitiendo modularidad y estabilidad.

---

## 📊 Monitoreo y Observabilidad  
La plataforma registra:

- Temperatura  
- CPU / RAM  
- Estado de discos  
- Estado de contenedores  
- Logs básicos  

---

## 🏗️ Mini Data Center — Arquitectura Física (Resumen)

- Raspberry Pi 5 como nodo principal  
- Almacenamiento NVMe  
- Red doméstica optimizada  
- UPS  
- Contenedores Docker  
- Túneles seguros  

---

## 🧠 Principios de Diseño

- Modularidad  
- Seguridad por defecto  
- Automatización  
- Observabilidad  
- Documentación viva  
- Continuidad operativa  

---

## ✔️ Conclusión  
La Raspberry Pi 5 se ha convertido en una plataforma operativa completa, capaz de alojar servicios reales con estándares profesionales.  
Esta documentación resume su arquitectura general sin exponer detalles internos.

Para más información:  
👉 **https://arquitecturadesistemas.cl**
