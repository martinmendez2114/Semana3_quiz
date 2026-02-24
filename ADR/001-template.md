ADR-001: Decisión de refactorización del módulo de autenticación
Contexto

El sistema implementa un mecanismo básico de registro y autenticación desarrollado con Spring Boot y acceso directo a PostgreSQL mediante JDBC. Tras realizar una revisión técnica del código, se identificaron múltiples vulnerabilidades de seguridad y problemas de mantenibilidad.

Entre los hallazgos más relevantes se encuentran:

Riesgo de SQL Injection por concatenación de parámetros.

Uso de MD5 como algoritmo de hashing.

Exposición de datos sensibles en las respuestas del API.

Credenciales de base de datos incluidas directamente en el código fuente.

Incumplimiento de principios de diseño como SRP.

Estas debilidades afectan la confidencialidad e integridad del sistema, además de dificultar su evolución y mantenimiento.

Decisión

Se determinó implementar las siguientes acciones correctivas:

Sustituir Statement por PreparedStatement para garantizar la correcta parametrización de consultas y eliminar el riesgo de SQL Injection.

Reemplazar MD5 por un algoritmo seguro como BCrypt, que incorpora salting automático y mayor resistencia ante ataques de fuerza bruta.

Eliminar cualquier dato sensible de las respuestas del API, especialmente hashes o información interna del proceso de autenticación.

Externalizar las credenciales de base de datos hacia variables de entorno o archivos de configuración protegidos.

Refactorizar AuthService para separar responsabilidades (hashing, validaciones, logging), alineándolo con el principio de responsabilidad única (SRP).

Consecuencias
Beneficios

Incremento significativo en el nivel de seguridad.

Mitigación de vulnerabilidades críticas.

Protección adecuada de credenciales de usuario.

Código más claro, modular y alineado con buenas prácticas.

Costos y riesgos

Inversión de tiempo en refactorización.

Posibles efectos secundarios si no se ejecutan pruebas completas.

Necesidad de migrar contraseñas existentes.

Ajustes en la configuración de despliegue.

Alternativas evaluadas

Reescribir completamente el módulo de autenticación
→ Descartado por su alto impacto en tiempo y riesgo de nuevos errores.

Corregir únicamente la vulnerabilidad de SQL Injection
→ Insuficiente, ya que no aborda el hashing inseguro ni la exposición de datos.

Mantener MD5 y simplemente ocultar el hash en la respuesta
→ No viable, debido a que MD5 es criptográficamente inseguro para almacenamiento de contraseñas.