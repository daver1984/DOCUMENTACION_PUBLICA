# Arquitectura de mi Plataforma Raspberry Pi 5  
### Documentación Pública — Versión Resumida  
### Autor: Dante Verdugo  
### Sitio Web: https://arquitecturadesistemas.cl

---

## 1. Introducción

Esta documentación presenta una visión general de la arquitectura que diseñé para mi 
plataforma personal basada en Raspberry Pi 5. Su objetivo es mostrar la estructura 
lógica, los servicios principales y los principios de diseño que utilizo para operar 
mi entorno como un mini data center personal.

La información aquí expuesta es **pública y resumida**, sin incluir detalles 
sensibles, configuraciones internas ni documentación operativa privada.

---

## 2. Objetivo de la Plataforma

Diseñar y operar una infraestructura personal:

- estable  
- automatizada  
- documentada  
- modular  
- segura  
- con continuidad operativa  

Esta plataforma sirve como:

- entorno de pruebas profesional  
- laboratorio de arquitectura y DevOps  
- servidor web personal  
- base para proyectos y experimentación  
- plataforma de automatización y monitoreo  

---

## 3. Arquitectura General (Resumen)

La plataforma se organiza en **capas**, siguiendo principios de arquitectura moderna:

### **Capa 1 — Infraestructura Física**
- Raspberry Pi 5 (8 GB RAM)  
- Almacenamiento NVMe M.2  
- Carcasa con ventilación activa  
- UPS doméstica para continuidad eléctrica  

### **Capa 2 — Sistema Operativo**
- Raspberry Pi OS (64 bits)  
- Configuración optimizada para servicios 24/7  

### **Capa 3 — Contenedores**
- Docker  
- Docker Compose  
- Servicios aislados y modulares  

### **Capa 4 — Red y Exposición**
- Nginx como reverse proxy  
- Cloudflare Tunnel para exposición segura  
- Certificados automáticos  
- DNS administrado en Cloudflare  

### **Capa 5 — Servicios**
- Sitio web profesional  
- Monitoreo y métricas  
- Servicios utilitarios (VPN, DNS, almacenamiento)  
- Automatizaciones programadas  

### **Capa 6 — Documentación**
- Documentación técnica oficial (privada)  
- Documentación pública (este documento)  
- Diagramas conceptuales  

---

## 4. Sitio Web Profesional

Mi sitio web **https://arquitecturadesistemas.cl** está alojado directamente en la 
Raspberry Pi 5, utilizando:

- **Astro** como framework web  
- **Nginx** como reverse proxy  
- **Cloudflare Tunnel** para exposición segura sin abrir puertos  
- Certificados automáticos  
- Logs y métricas básicas  

El sitio es estático, rápido y optimizado para dispositivos móviles.

---

## 5. Servicios Dockerizados (Resumen Público)

La plataforma ejecuta múltiples servicios en contenedores Docker.  
A continuación se presenta una lista **resumida** de algunos de ellos:

- Sitio web profesional  
- Pi‑hole (DNS filtrado)  
- WireGuard (VPN personal)  
- Samba (almacenamiento interno)  
- Servicios de monitoreo  
- Automatizaciones programadas  
- Utilidades operativas  

Cada servicio se ejecuta en su propio contenedor, permitiendo:

- independencia  
- facilidad de actualización  
- restauración rápida  
- modularidad  
- estabilidad  

---

## 6. Monitoreo y Observabilidad

La plataforma cuenta con monitoreo básico para:

- temperatura  
- uso de CPU y RAM  
- estado de discos  
- estado de contenedores  
- logs de servicios  

El objetivo es mantener visibilidad del estado general del sistema y detectar 
anomalías de forma temprana.

---

## 7. Mini Data Center — Arquitectura Física (Resumen)

Mi mini data center está compuesto por:

- Raspberry Pi 5 como nodo principal  
- Almacenamiento NVMe  
- Red doméstica optimizada  
- UPS para continuidad  
- Contenedores Docker como capa de servicios  
- Túneles seguros para exposición externa  

Este diseño permite operar servicios reales con un enfoque profesional, manteniendo 
estabilidad y continuidad.

---

## 8. Principios de Diseño

La plataforma se construyó siguiendo principios que aplico en entornos profesionales:

- **Modularidad:** cada servicio es independiente  
- **Seguridad por defecto:** túneles seguros, certificados automáticos  
- **Automatización:** tareas programadas, rutinas de mantenimiento  
- **Observabilidad:** métricas y logs  
- **Documentación viva:** cambios registrados y mantenidos  
- **Continuidad operativa:** UPS, monitoreo y contenedores  

---

## 9. Conclusión

La Raspberry Pi 5 se ha convertido en una plataforma operativa completa, capaz de 
alojar servicios reales con estándares profesionales. Esta documentación pública 
resume su arquitectura general, sin exponer detalles internos, y sirve como referencia 
para quienes deseen conocer mi enfoque de diseño, operación y continuidad.

Para más información, visita mi sitio web:  
**https://arquitecturadesistemas.cl**
