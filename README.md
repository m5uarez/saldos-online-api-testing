# Homologación API "Consulta de Cuentas y Saldos" — Testing Funcional y de Performance

Colección de Postman para el proceso de homologación de una API bancaria REST (consulta de cuentas y saldos), integrada con un proveedor de servicios financieros externo. El proyecto cubre testing funcional, validación de esquema de datos y pruebas de performance/carga, como parte de un proceso real de certificación de un servicio antes de su paso a producción.

## Objetivo

Validar que la implementación del servicio cumpla con la especificación técnica acordada (contrato de API), detectar desvíos de forma temprana, y generar evidencia estructurada para reportarlos al equipo responsable del desarrollo.

## Qué incluye la colección

- **Testing funcional**: validación de status codes, estructura de respuesta (JSON schema) y tipos de dato para cada caso de uso definido en la especificación (consulta exitosa, múltiples cuentas, CBU inválido, CBU vacío, credenciales inválidas, autorización insuficiente, casos mixtos de éxito/error).
- **Testing de performance**: pruebas de carga con usuarios virtuales concurrentes y datasets parametrizados (data-driven testing), para identificar puntos de degradación y contención bajo distintos niveles de concurrencia.
- **Scripts de validación reutilizables**: aserciones en JavaScript (Postman Tests) que verifican estructura, tipos de dato y reglas de negocio en cada respuesta, tolerantes a variantes de formato válidas según lo acordado con el proveedor de la integración.

## Hallazgos relevantes del proceso

Durante la homologación se identificaron y reportaron desvíos entre la respuesta real del servicio y el contrato definido en la especificación técnica (tipos de dato incorrectos, estructuras no conformes al esquema, inconsistencia en el manejo de errores parciales). Todos los hallazgos fueron reportados, corregidos por el proveedor y re-verificados antes del cierre del proceso.

Las pruebas de performance permitieron además identificar un patrón de degradación progresiva del tiempo de respuesta a partir de cierto nivel de concurrencia, aportando evidencia concreta (percentiles P90/P95/P99, tasa de fallos) para escalar el hallazgo.

## Tecnologías utilizadas

- **Postman** — diseño de colección, scripts de test (JavaScript), Collection Runner
- **JSON** — datasets para pruebas data-driven
- **Newman** (opcional) — ejecución de la colección vía CLI para integración en pipelines de CI/CD

## Estructura de la colección

```
Accounts
├── GET - Cuenta por un CBU
├── GET - Sin autorización (403)
├── GET - Caso Mixto
├── GET - Varias cuentas por CBU
├── GET - CBU inválido
└── GET - CBU vacío

Authentication
└── GET - Credenciales inválidas

Performance
└── GET - Carga con múltiples CBU (CSV)
```

## Estructura del repositorio

```
saldos-online-api-testing/
├── .gitignore
├── README.md
├── collection/
│   └── Saldos Online API Testing.postman_collectionC.json
└── environment/
    └── SaldosOnline-PreProd-QNet.postman_environmentC.json
```

## Cómo importar y ejecutar la colección

1. Abrir Postman → **Import** → seleccionar el archivo dentro de `collection/`.
2. Importar también el environment dentro de `environment/` y seleccionarlo como environment activo (esquina superior derecha de Postman).
3. Completar las variables vacías del environment con tus propios valores de prueba:

   | Variable | Descripción |
   |---|---|
   | `base_url` | URL base del ambiente de pruebas |
   | `app_id` / `app_key` | Credenciales de la aplicación con permisos habilitados |
   | `app_id_sin_permisos` / `app_key_sin_permisos` | Credenciales sin autorización, para el caso negativo de 403 |
   | `id_channel` | Identificador de canal |
   | `single_cbu` | Un CBU válido para consulta simple |
   | `multiple_cbu` | Lista de CBU válidos para consulta múltiple |
   | `invalid_cbu` | CBU con formato inválido, para el caso negativo |
   | `fecha_yyMMdd` | Fecha en formato yyMMdd, usada en los request dependientes de fecha |

4. Ejecutar los requests individualmente, o correr la carpeta completa con el **Collection Runner** para el flujo funcional.
5. (Opcional) Ejecutar vía CLI con Newman para integrarlo a un pipeline:

   ```bash
   newman run "collection/Saldos Online API Testing.postman_collectionC.json" -e "environment/SaldosOnline-PreProd-QNet.postman_environmentC.json"
   ```

## Nota sobre datos sensibles

El environment se comparte **sin valores reales** (todas las variables están vacías). Para ejecutar la colección es necesario completar cada variable con credenciales y datos de prueba propios del ambiente contra el que se vaya a correr. Ningún dato de producción, credencial real ni información de clientes forma parte de este repositorio.
