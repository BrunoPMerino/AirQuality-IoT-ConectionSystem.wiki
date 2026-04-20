# Sistema IoT de Monitoreo de Calidad del Aire con Fusión de Datos

## Introducción

La calidad del aire en la región de Sabana Centro (Cundinamarca) representa un problema relevante de salud pública debido a la exposición a contaminantes como el material particulado fino (PM2.5) y gases nocivos.

De acuerdo con reportes de entidades ambientales como la CAR y organizaciones como Greenpeace, la exposición prolongada a estos contaminantes está asociada con enfermedades respiratorias y cardiovasculares, especialmente en poblaciones vulnerables.

En particular, se ha identificado que actividades industriales y condiciones atmosféricas específicas en la Sabana de Bogotá generan concentraciones de material particulado que pueden superar los niveles recomendados, lo que evidencia la necesidad de sistemas de monitoreo más cercanos y distribuidos.

---

## Problema

Las estaciones oficiales de monitoreo presentan limitaciones:

- Baja resolución espacial (no cubren todos los puntos críticos)
- Falta de monitoreo en microentornos urbanos
- Acceso limitado a datos en tiempo real por parte de la comunidad

Esto dificulta la detección temprana de eventos de contaminación y la toma de decisiones oportunas.

---

## Solución Propuesta

Se propone el desarrollo de un sistema IoT de bajo costo que permita:

- Monitorear en tiempo real variables críticas de calidad del aire  
- Integrar múltiples señales mediante lógica de fusión de datos  
- Generar alertas tempranas locales  
- Proporcionar acceso remoto mediante un dashboard web dentro de una red WLAN  

El sistema está basado en un microcontrolador ESP32 que integra capacidades de procesamiento, conectividad y servidor web embebido.

---

## Evolución del Sistema

### Primer Corte

En la primera fase se desarrolló un sistema embebido con:

- Sensores ambientales (PM2.5, gases, temperatura, humedad)
- Lógica de fusión de datos
- Alertas locales (LED, buzzer, LCD)

Limitaciones:

- No había conectividad  
- No existía acceso remoto  
- No se almacenaba histórico  
- No había interacción con el sistema  

---

### Segundo Corte

El sistema evolucionó hacia una solución IoT completa incorporando:

- Conectividad WiFi (WLAN local)
- Servidor web embebido en el ESP32
- Dashboard accesible desde navegador
- Histórico de datos en memoria
- Control remoto de alarmas
- Arquitectura multitarea (FreeRTOS)

---

## Calendario de Reuniones y Seguimiento

### Inicio del segundo corte: 6 de abril

---

### Lunes 6 de abril – Organización y asignación de tareas

**Objetivos:**

- Definir el alcance del segundo corte enfocado en IoT.  
- Establecer la arquitectura del sistema con conectividad (ESP32 + servidor web).  
- Distribuir responsabilidades entre los integrantes (hardware, software, dashboard).  
- Planificar el desarrollo del sistema multitarea y la integración de componentes.  

---

### Lunes 13 de abril – Revisión de avances y resolución de dudas

**Objetivos:**

- Verificar funcionamiento del sistema con conectividad WiFi.  
- Validar el envío de datos al dashboard en tiempo real.  
- Revisar integración entre sensores, lógica de fusión y servidor web.  
- Resolver problemas técnicos (lecturas inestables, comunicación, endpoints HTTP).  
- Ajustar el modelo de fusión según el comportamiento observado.  

---

### Lunes 19 de abril – Ajustes finales y entrega del proyecto

**Objetivos:**

- Validar funcionamiento completo del sistema (hardware + software + IoT).  
- Verificar estabilidad del sistema en operación continua.  
- Ajustar comportamiento de actuadores (LED, buzzer, LCD).  
- Revisar funcionamiento del dashboard (datos, histórico y control remoto).  
- Realizar pruebas finales según el protocolo definido.  
- Consolidar documentación y preparar entrega final del proyecto.  

---

## Variables Monitoreadas

El sistema mide:

- Material particulado (PM2.5)
- Gases contaminantes (estimados mediante MQ135)
- Temperatura
- Humedad
- Presión atmosférica

---

## Criterios de Evaluación de la Calidad del Aire

Los rangos utilizados para clasificar la calidad del aire se basan en recomendaciones de organismos internacionales como la **Organización Mundial de la Salud (OMS)** y estándares de calidad del aire.

Por ejemplo, para PM2.5:

- 0 – 15 µg/m³ → Bueno  
- 15 – 35 µg/m³ → Moderado  
- > 35 µg/m³ → Riesgoso  

Estos valores se adaptan para el contexto del sistema como base para la lógica de fusión.

---

## Estándares de Ingeniería Aplicados

Durante el diseño e implementación del sistema se aplicaron los siguientes principios:

- **Arquitectura en capas (Layered Architecture)**  
- **Diseño modular**  
- **Sistemas en tiempo real (soft real-time)**  
- **Multitarea (FreeRTOS)**  
- **Comunicación basada en HTTP**  

---

## Alcance del Sistema

El sistema permite:

- Monitoreo local en tiempo real  
- Visualización mediante interfaz web  
- Generación de alertas físicas  
- Registro de datos recientes  
- Interacción con el sistema (control de alarmas)  

No incluye:

- Integración con servicios en la nube  
- Monitoreo distribuido a gran escala  
- Calibración certificada de sensores  

---

## Estructura de la Documentación

La Wiki está organizada en las siguientes secciones:

- Arquitectura del Sistema  
- Diseño Hardware  
- Diseño de Software  
- Modelo de Fusión de Datos  
- Configuración Experimental y Resultados  
- Análisis y Discusión  
- Autoevaluación del Protocolo de Pruebas  
- Restricciones de Diseño  
- Uso de Inteligencia Artificial  
- Mejoras Futuras  

---

## Conclusión

Este proyecto representa la transición de un sistema embebido tradicional a un sistema IoT funcional, integrando monitoreo ambiental, procesamiento de datos y visualización remota.

La solución desarrollada permite mejorar la accesibilidad a información ambiental y facilita la detección temprana de condiciones críticas de calidad del aire.