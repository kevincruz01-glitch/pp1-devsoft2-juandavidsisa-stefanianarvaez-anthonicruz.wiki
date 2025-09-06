Welcome to the pp1-devsoft2-juandavidsisa-stefanianarvaez-anthonicruz wiki!


guerrileros
# 📌 Sistema de Monitoreo Remoto - Documentación de Requisitos

## 1. Requerimientos Funcionales (RF)

- **RF-01:** El sistema debe permitir a los usuarios autenticarse de manera segura en un tiempo máximo de 3 segundos, evitando intentos de suplantación.  
- **RF-02:** El sistema debe permitir a los usuarios registrar, consultar, modificar y eliminar múltiples ubicaciones, con respuesta en máximo 2 segundos.  
- **RF-03:** El sistema debe permitir la creación, modificación y eliminación de reglas de monitoreo, que deben estar activas en un máximo de 5 segundos.  
- **RF-04:** El sistema debe generar alertas en tiempo real (≤2 segundos) ante eventos definidos, notificando a usuarios, familiares y autoridades.  
- **RF-05:** El sistema debe proveer un botón de pánico físico y digital, cuya señal debe recibirse y procesarse en la central en ≤1 segundo.  
- **RF-06:** El sistema debe permitir la generación de reportes de monitoreo por rangos de fecha en un tiempo máximo de 3 segundos.  
- **RF-07:** El sistema debe permitir la visualización de eventos ocurridos en las últimas 24 horas y las reglas ejecutadas en un tiempo máximo de 2 segundos.  
- **RF-08:** El sistema debe permitir a los operadores visualizar ubicaciones en un mapa y filtrar por sectores, con tiempo de carga máximo de 2 segundos.  
- **RF-09:** El sistema debe registrar todas las acciones realizadas por los operadores para fines de auditoría y trazabilidad.  
- **RF-10:** El sistema debe permitir el análisis predictivo de eventos mediante modelos de analítica avanzada en un tiempo máximo de 4 segundos, accesible solo por operadores autorizados.  

---

## 2. Requerimientos No Funcionales (RNF)

- **RNF-01:** El sistema debe estar disponible 7x24x365 con una disponibilidad mínima del 99.95%.  
- **RNF-02:** El sistema debe procesar normalmente hasta 10,000 señales por minuto y soportar picos de hasta 50,000 señales por minuto.  
- **RNF-03:** El sistema debe soportar entre 20 y 100 operadores simultáneos sin degradación del servicio.  
- **RNF-04:** Todas las comunicaciones entre sensores, aplicaciones y la central deben estar cifradas para garantizar seguridad.  
- **RNF-05:** El sistema debe implementar mecanismos para prevenir suplantación de identidad y el procesamiento de señales falsas.  
- **RNF-06:** Los cambios relacionados con sensores deben realizarse en un máximo de 20 horas/hombre.  
- **RNF-07:** Los cambios relacionados con aspectos legales, monetarios o regulatorios deben implementarse en un máximo de 40 horas/hombre.  
- **RNF-08:** La interfaz de usuario web y móvil debe ser intuitiva y responder en un tiempo menor a 3 segundos.  
- **RNF-09:** El sistema debe ser multilenguaje para soportar la operación internacional en diferentes países.  
- **RNF-10:** El sistema debe desarrollarse en Python, utilizando Visual Studio Code como IDE y PostgreSQL como base de datos.  

---

## 3. Historias de Usuario

| ID    | Historia de Usuario | Criterios de Aceptación |
|-------|---------------------|--------------------------|
| **HU-01** | Como usuario, quiero iniciar sesión de forma rápida y segura, para acceder a mis ubicaciones sin riesgo de suplantación. | - El login no debe superar 3 segundos.<br>- Si el usuario ingresa credenciales inválidas, el sistema debe rechazar el acceso. |
| **HU-02** | Como usuario, quiero registrar múltiples ubicaciones (casa, oficina, etc.), para monitorearlas desde un solo lugar. | - Debe permitir agregar, editar y eliminar ubicaciones.<br>- La consulta de ubicaciones no debe superar 2 segundos. |
| **HU-03** | Como usuario, quiero definir reglas de monitoreo (ej. si puerta se abre, enviar alerta), para personalizar mis alertas. | - Una regla definida debe estar operativa en máximo 5 segundos.<br>- El sistema debe impedir reglas inválidas o duplicadas. |
| **HU-04** | Como usuario, quiero recibir alertas en tiempo real cuando ocurra un evento, para reaccionar de inmediato. | - Las alertas deben enviarse a celulares, familiares o autoridades.<br>- La notificación debe generarse en máximo 2 segundos tras el evento. |
| **HU-05** | Como usuario, quiero un botón de pánico físico y digital, para solicitar ayuda inmediata. | - Debe estar disponible en todo momento (99.95%).<br>- La señal debe llegar al operador en menos de 1 segundo. |
| **HU-06** | Como usuario, quiero generar reportes de eventos por rango de fechas, para analizar la seguridad de mis ubicaciones. | - El reporte debe generarse en máximo 3 segundos.<br>- Solo el usuario autenticado puede acceder a sus reportes. |
| **HU-07** | Como operador, quiero analizar patrones de eventos, para predecir posibles emergencias. | - El modelo predictivo debe procesarse en máximo 4 segundos.<br>- Solo operadores autorizados pueden acceder a esta funcionalidad. |
| **HU-08** | Como operador, quiero ver las ubicaciones en un mapa, para identificar rápidamente problemas en una zona. | - La visualización de un sector debe cargarse en máximo 2 segundos.<br>- Si una ubicación pierde conexión, debe mostrarse en 1 segundo. |
| **HU-09** | Como administrador, quiero registrar todas las acciones de los operadores, para garantizar trazabilidad y seguridad. | - Cada acción debe quedar registrada en la base de datos.<br>- El log debe ser accesible solo a roles autorizados. |
| **HU-10** | Como administrador, quiero que el sistema soporte picos de hasta 50,000 señales/min, para garantizar estabilidad. | - En condiciones normales debe soportar 10,000 señales/min.<br>- En condiciones pico debe mantener disponibilidad sin pérdida de datos. |

---

## 4. Restricciones y Objetivos de Negocio

**Objetivos de negocio:**
- Llegar a 30,000 clientes en 12 meses.  
- Incursionar en 10 países en 3 años.  
- Ser líder regional en monitoreo remoto.  
- Ofrecer servicios diferenciadores (seguridad, sensores ambientales, salud, analítica predictiva).  

**Restricciones de negocio:**
- Presupuesto limitado a 4 desarrolladores durante 12 meses.  
- El sistema debe estar en producción en máximo 12 meses.  
- La arquitectura debe estar lista en 4 meses.  

**Restricciones tecnológicas:**
- Lenguaje: Python  
- IDE: Visual Studio Code  
- Base de datos: PostgreSQL  
- Disponibilidad mínima: 99.95%  

---

## 5. Atributos de Calidad derivados de los RNF

- **Disponibilidad:** 99.95% 24/7.  
- **Rendimiento:** respuestas ≤2–5s.  
- **Escalabilidad:** hasta 50,000 señales/min y 100 operadores.  
- **Seguridad:** protección contra suplantaciones, cifrado de datos.  
- **Mantenibilidad:** cambios en ≤20–40h.  
- **Usabilidad:** apps web y móviles accesibles.  
- **Auditabilidad:** registro completo de operadores.  
- **Fiabilidad:** sin procesamiento de señales falsas.  

---

## 6. Requisitos Arquitectónicamente Significativos (ASR)

1. Disponibilidad 99.95% del sistema central y botón de pánico.  
2. Bajo tiempo de respuesta (2–5s en consultas, 1s en alarmas).  
3. Escalabilidad (50,000 señales/min, 100 operadores).  
4. Seguridad (autenticación robusta, privacidad de datos).  
5. Mantenibilidad (cambios rápidos en sensores y leyes).  
6. Analítica predictiva (≤4s, acceso restringido).  

---

## 7. Priorización de ASR mediante escenarios de calidad

| ASR                   | Escenario de Calidad                          | Prioridad |
|-----------------------|-----------------------------------------------|-----------|
| Disponibilidad        | Botón de pánico siempre disponible             | Alta      |
| Rendimiento           | Procesar señales en <2s y reglas en <5s        | Alta      |
| Escalabilidad         | Soportar 50,000 señales/min                    | Alta      |
| Seguridad             | Evitar suplantación y fuga de datos            | Alta      |
| Analítica predictiva  | Modelos en ≤4s, uso restringido                 | Media     |
| Mantenibilidad        | Cambios en ≤20–40h                             | Media     |

---

## 8. Vistas de Arquitectura

**Vista de Contexto:**  
- **Actores:** usuarios finales (app web/móvil), operadores de la central, servicios externos (policía, bomberos).  
- **Sistema central:** recibe señales, procesa reglas, envía alertas, genera reportes y analítica.  

**Vista Funcional:**  
- **Módulos:**  
  - Gestión de usuarios  
  - Gestión de ubicaciones y reglas  
  - Procesamiento de eventos/alertas  
  - Botón de pánico  
  - Reportes  
  - Analítica predictiva  
  - Auditoría  
  - Gestión de operadores  

<img width="432" height="246" alt="trabajo" src="https://github.com/user-attachments/assets/4942d284-0c7a-45c8-b7ed-c022384ab6bc" />


grupo 
juan david sisa id:407452
anthoni cruz id:406969
sthefania narvaez id:407492
