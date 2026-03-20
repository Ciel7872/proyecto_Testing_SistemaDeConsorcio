
# 🏢 QA Manual Testing - Sistema de Gestión de Consorcios

Este repositorio contiene la documentación, planificación y ejecución de pruebas manuales para un Sistema de Gestión de Consorcios. El proyecto simula un entorno de trabajo ágil, enfocándose fuertemente en la calidad de módulos transaccionales y de gestión de usuarios.

## Link Plan Prueba:
https://docs.google.com/spreadsheets/d/1ediNniJS4FyxVgR4RBtANAP1f5P5B6_H/edit?usp=sharing&ouid=106623639271693051993&rtpof=true&sd=true

![alt text](PlanDePrueba.png)

## 🎯 Objetivo del Proyecto
Asegurar la calidad y el correcto funcionamiento de las reglas de negocio del sistema, validando tanto los flujos de "Happy Path" como los "Edge Cases", con especial atención en la integridad de los datos financieros (pagos y generación de deudas).

## 🛠️ Herramientas y Metodología
* **Metodología:** Simulación de entorno Ágil (Scrum/Kanban).
* **Gestión de Pruebas y Bugs:** Trello (Trackeo de incidencias, asignación de tareas y estados de los tickets).
* **Diseño de Casos de Prueba:** Black-box testing, partición de equivalencia y análisis de valores límite. Documentación estructurada en hojas de cálculo.
* **Análisis de Requerimientos:** Extracción de escenarios de prueba a partir de documentación técnica.

## 📊 Módulos Evaluados (Casos de Prueba)

1. **🔐 Autenticación y Seguridad:** Validación de login, recuperación de contraseñas y control de accesos según roles.
2. **💳 Pagos y Transacciones:** Pruebas exhaustivas sobre la pasarela de pagos, validación de estados de transacción y generación de comprobantes.
3. **📉 Deudas y Notificaciones:** Verificación de la lógica de cálculo de morosidad, recargos y disparos de alertas automáticas.
4. **🎟️ Cupones:** Validación de reglas de negocio para la aplicación de descuentos y generación de cupones válidos/inválidos.
5. **👥 Gestión de Vecinos y Reclamos:** Pruebas de ABM (Alta, Baja, Modificación) de usuarios y ciclo de vida de un ticket de reclamo.

## 🚀 Cómo navegar por este repositorio
1. En la raíz se encuentra el documento de requerimientos base.
2. En `/Evidence` se adjuntan capturas del tablero Kanban utilizado para la gestión del ciclo de vida de los bugs.

## 💡 Próximos Pasos (Roadmap)
* Automatización de los flujos críticos (Login y Pagos) utilizando **Selenium WebDriver** y **Serenity BDD**.
* Integración de consultas **SQL** para validar el impacto de las transacciones directamente en la base de datos.