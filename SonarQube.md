* Análisis de Calid# Análisis de Calidad con SonarQube

* Descripción
Se realizó el análisis del proyecto backend utilizando SonarQube con el objetivo de evaluar la calidad del código en términos de cobertura de pruebas, seguridad, mantenibilidad y confiabilidad.

---
*  Resultados

- Cobertura de pruebas:88.0%
- Seguridad: 0 issues
- Confiabilidad: 0 issues
- Mantenibilidad: 0 issues
- Issues aceptados: 0
- Duplicación: 0.7%

---

*  Pruebas realizadas

Para alcanzar la cobertura del 88%, se implementaron pruebas unitarias enfocadas en las principales capas del sistema:

*  Pruebas de repositorio (Repository)

Se realizaron pruebas sobre el repositorio `CompanyRepository`, verificando:

- Existencia de empresas por NIT (`existsByNit`)
- Existencia de empresas por nombre (`existsByName`)
- Persistencia y consulta de datos

Estas pruebas garantizan el correcto acceso a la base de datos.

---

* Pruebas de servicio (Service)

Se probaron los métodos del `CompanyService`:

- `findAll()`
- `findById()`
- `create()`
- `update()`
- `delete()`

Validando:

- Correcto flujo de datos
- Manejo de casos donde la empresa no existe
- Integridad de la lógica de negocio

---

*  Pruebas de controlador (Controller)

Se probaron los endpoints REST del sistema:

- `GET /api/companies`
- `GET /api/companies/{id}`
- `POST /api/companies`
- `PUT /api/companies/{id}`
- `DELETE /api/companies/{id}`

Validando:

- Respuestas HTTP correctas (200, 201, 204)
- Manejo adecuado de errores
- Integración correcta con la capa de servicio

---
* Herramientas utilizadas

Para la implementación y ejecución de las pruebas se utilizaron:

- JUnit
- Spring Boot Test
- Mockito (para simulación de dependencias)

---

*  Interpretación de resultados

El proyecto presenta una cobertura de pruebas del 88%, lo que indica que la mayoría del código ha sido validado mediante pruebas automatizadas.

Además, no existen issues abiertos en las categorías de seguridad, confiabilidad y mantenibilidad, lo que demuestra que los problemas detectados previamente fueron solucionados.

---

* Conclusión

El sistema cumple con buenos estándares de calidad:

- Alta cobertura de pruebas (88%)
- No presenta issues abiertos
- Código mantenible, confiable y seguro

Esto garantiza que el sistema es estable y está preparado para continuar su desarrollo o despliegue.

---

## Evidencia

El análisis fue realizado en la plataforma SonarQube institucional del proyecto:

https://sonarqube.inphotech.co/sonar/dashboard?id=Antes-de-presentar

> Nota: el acceso requiere credenciales institucionales.