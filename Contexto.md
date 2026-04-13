# Contexto y Evolución del Sistema

## 1. Contexto del Problema

La calidad del aire en la región Sabana Centro (Cundinamarca) representa un riesgo significativo para la salud pública debido a la presencia de contaminantes como material particulado (PM2.5 / PM10) y gases nocivos.

Las estaciones de monitoreo oficiales presentan limitaciones en cobertura y resolución espacial, lo que dificulta la detección de condiciones críticas en microentornos urbanos.

En este contexto, surge la necesidad de desarrollar soluciones tecnológicas de bajo costo que permitan:

- Monitoreo distribuido y continuo  
- Detección temprana de condiciones peligrosas  
- Acceso oportuno a la información por parte de las autoridades  

El Internet de las Cosas (IoT) se presenta como una alternativa viable para abordar este problema mediante sistemas embebidos interconectados.

---

## 2. Sistema Desarrollado en el Primer Corte

En la primera fase del proyecto se diseñó e implementó un prototipo embebido basado en un microcontrolador, enfocado en:

### Capacidades implementadas

- Medición de variables ambientales:
  - Material particulado (PMS5003)
  - Gases (MQ135)
  - Temperatura, humedad y presión (BME280)

- Lógica de fusión de datos:
  - Integración de múltiples variables
  - Generación de un índice compuesto de calidad del aire

- Sistema de alertas locales:
  - LED RGB (estado visual)
  - Buzzer (alerta sonora)
  - Pantalla LCD (visualización de variables)

### Limitaciones del sistema

A pesar de ser funcional, el sistema presentaba limitaciones importantes:

- No contaba con conectividad  
- No permitía acceso remoto a la información  
- No almacenaba histórico de datos  
- La visualización estaba limitada al dispositivo físico  
- No permitía interacción externa con el sistema  

En consecuencia, el sistema operaba como un dispositivo autónomo, sin integración en un ecosistema IoT.

---

## 3. Requerimientos del Segundo Corte

Para la segunda fase del proyecto, se planteó la evolución del sistema hacia una solución IoT completa, incorporando los siguientes requerimientos:

### Conectividad

- Integración a una red WLAN local  
- Acceso desde dispositivos conectados (PC o móvil)  

### Servidor Web Embebido

- Implementación de un servidor web dentro del microcontrolador  
- Acceso al sistema mediante navegador  

### Dashboard de Visualización

- Visualización en tiempo real de variables  
- Representación del estado del aire  
- Interfaz accesible y comprensible  

### Histórico de Datos

- Registro de mediciones recientes  
- Visualización de tendencias  

### Interacción con el Sistema

- Posibilidad de desactivar alarmas físicas desde la interfaz web  

### Restricciones Técnicas

- Uso de microcontroladores (sin Raspberry Pi)  
- No uso de MQTT  
- Operación dentro de red local  

---

## 4. Sistema Actual (Segundo Corte)

El sistema fue rediseñado e implementado utilizando un **ESP32**, permitiendo integrar capacidades de conectividad y procesamiento avanzado.

### Nuevas capacidades incorporadas

#### Conectividad IoT

- Conexión a red WiFi local  
- Acceso desde navegador web  

#### Servidor Web Embebido

- Implementación de servidor HTTP en el ESP32  
- Exposición de endpoints para consulta de datos  

#### Dashboard Web

- Visualización en tiempo real  
- Indicadores de estado del aire  
- Interfaz accesible desde múltiples dispositivos  

#### Histórico de Datos

- Implementación de buffer circular en memoria  
- Registro de múltiples muestras ambientales  
- Visualización de comportamiento en el tiempo  

#### Control Remoto

- Interacción desde el dashboard  
- Capacidad de desactivar alarmas  

#### Multitarea (FreeRTOS)

- Separación de tareas:
  - Lectura de sensores  
  - Servidor web  
  - Control de actuadores  

Esto permite un sistema más robusto, estable y escalable.

---

## 5. Evolución del Sistema

La evolución del proyecto puede resumirse de la siguiente manera:

| Característica | Primer Corte | Segundo Corte |
|--------------|-------------|--------------|
| Sensado ambiental | ✔ | ✔ |
| Lógica de fusión | ✔ | ✔ |
| Alertas locales | ✔ | ✔ |
| Conectividad | ❌ | ✔ |
| Dashboard web | ❌ | ✔ |
| Histórico de datos | ❌ | ✔ |
| Control remoto | ❌ | ✔ |
| Multitarea | ❌ | ✔ |

---

## 6. Conclusión

La evolución del sistema representa el paso de un prototipo embebido autónomo a un sistema IoT funcional, capaz de:

- Monitorear variables ambientales en tiempo real  
- Procesar información mediante lógica de fusión  
- Comunicar resultados a través de una interfaz web  
- Permitir interacción con el sistema  

Este avance permite una mejor toma de decisiones por parte de los usuarios y autoridades, alineándose con los objetivos del reto planteado.
