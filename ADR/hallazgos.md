| #  | Descripción del hallazgo                                                                             | Archivo             | Línea aprox. | Principio afectado                             | Nivel de riesgo |
| -- | ---------------------------------------------------------------------------------------------------- | ------------------- | ------------ | ---------------------------------------------- | --------------- |
| 1  | Construcción dinámica de consultas SQL mediante concatenación de parámetros del usuario (`username`) | UserRepository.java | 17–22        | Seguridad — Prevención de SQL Injection        | Alto            |
| 2  | Implementación de `Statement` en lugar de `PreparedStatement` para ejecutar consultas                | UserRepository.java | 18 / 33      | Seguridad — Inyección SQL                      | Alto            |
| 3  | Credenciales de conexión a base de datos embebidas directamente en el código                         | UserRepository.java | 10–12        | Seguridad — Gestión de secretos                | Alto            |
| 4  | Aplicación del algoritmo MD5 para el hash de contraseñas                                             | AuthService.java    | 63           | Seguridad — Algoritmo criptográfico obsoleto   | Alto            |
| 5  | Inclusión del hash de contraseña en la respuesta del endpoint de login                               | AuthService.java    | 25 / 31      | Seguridad — Exposición de información sensible | Alto            |
| 6  | Definición de atributos públicos en la clase `User`, sin encapsulación adecuada                      | User.java           | 3–7          | Clean Code — Encapsulación / SOLID (SRP)       | Medio           |
| 7  | Uso de nombres de variables poco descriptivos (`s`, `r`, `c`, `x`, `hp`)                             | Varias clases       | Varias       | Clean Code — Buenas prácticas de nombrado      | Bajo            |
| 8  | Comentarios redundantes que no aportan información relevante                                         | AuthService.java    | 15 / 37      | Clean Code — Comentarios innecesarios          | Bajo            |
| 9  | Incumplimiento del principio de responsabilidad única (SRP) en `AuthService`                         | AuthService.java    | General      | SOLID — Single Responsibility Principle        | Medio           |
| 10 | Ausencia de cierre explícito de recursos JDBC (riesgo de fugas de conexión)                          | UserRepository.java | General      | Buenas prácticas — Manejo de recursos          | Medio           |


Resultados de Pruebas Funcionales
🧪 Prueba 1 — Autenticación válida

Request

POST /login?u=admin&p=12345

Respuesta

{
  "ok": true,
  "user": "admin",
  "hash": "827ccb0eea8a706c4c34a16891f84e7b"
}
Evaluación

La respuesta incluye un campo hash correspondiente al MD5 de la contraseña suministrada.

Observación de seguridad

El hash de una contraseña constituye información sensible y no debe enviarse al cliente. Aunque no se exponga la contraseña en texto plano, divulgar su hash puede facilitar ataques de fuerza bruta o análisis de credenciales.

Conclusión

Se evidencia una mala práctica relacionada con la mínima exposición de información sensible en APIs.

Nivel de riesgo: Alto

🧪 Prueba 2 — Intento de SQL Injection

Request

POST /login?u=admin'--&p=cualquiercosa

Respuesta

{
  "ok": false,
  "hash": "f73862908453012d17eb1d60240d95d1"
}
Evaluación

El login fue rechazado; sin embargo, la entrada maliciosa altera la estructura de la consulta SQL debido al uso de concatenación directa.

El payload '-- introduce un comentario SQL que puede modificar la lógica original del query.

Observación de seguridad

La aplicación es vulnerable a SQL Injection porque:

Construye consultas mediante concatenación de strings.

Utiliza Statement en vez de PreparedStatement.

En un entorno productivo, esta vulnerabilidad podría permitir:

Evadir autenticación

Acceder a información no autorizada

Modificar o eliminar datos

Comprometer la integridad de la base de datos

Conclusión

Existe una vulnerabilidad crítica que debe ser mitigada de inmediato.

Nivel de riesgo: Crítico

🧪 Prueba 3 — Validación de contraseña débil

Requests

POST /register?u=test&p=123&e=test@test.com

POST /register?u=test&p=1234&e=test@test.com

Respuestas

Para p=123:

{
  "ok": false
}

Para p=1234:

{
  "ok": true,
  "user": "test"
}
Evaluación

La contraseña de tres caracteres fue rechazada, mientras que una de cuatro caracteres fue aceptada.

La única validación implementada consiste en verificar que la longitud sea mayor a tres caracteres.

Observación de seguridad

Esta política es insuficiente para garantizar contraseñas robustas. No se exigen:

Mayúsculas o minúsculas

Números y caracteres especiales

Longitud mínima adecuada

Reglas de complejidad

Conclusión

La validación actual representa una política de contraseñas débil que incrementa el riesgo de comprometer cuentas.

Nivel de riesgo: Medio