***

# Resumen de Eventos y Publicadores/Suscriptores

| Evento                   | Publicador                | Suscriptores                      | Tópico Pulsar  |
|--------------------------|---------------------------|---------------------------------|----------------|
| EventoRegistrado          | Registro de Eventos       | Seguimiento de Referidos, Notificaciones | comandos-eventos        |
| ReferidoGenerado          | Seguimiento de Referidos  | Procesamiento de Pagos, Notificaciones    | comandos-referidos      |
| VentaReferidaConfirmada   | Seguimiento de Referidos  | Procesamiento de Pagos, Notificaciones    | comandos-referidos      |
| PagoSolicitado           | Procesamiento de Pagos    | Sistemas externos, Notificaciones           | comandos-pagos          |
| PagoCompletado           | Procesamiento de Pagos    | Notificaciones                     | comandos-pagos          |
| PagoRechazado           | Procesamiento de Pagos    | Notificaciones                     | comandos-pagos          |

***

# Microservicio 1: Registro de Eventos

### Responsabilidades

- Registrar eventos clave del negocio (registro de usuario, compra, u otros eventos relevantes).
- Publicar el evento con toda la información (evento gordo) para que otros microservicios reaccionen.
- Consultar los eventos registrados por usuario.

### Comando

- **Nombre:** RegistrarEventoCommand  
- **Endpoint:** POST `/eventos`  
- **Request:**
```json
{
    "tipoEvento": "venta_creada",
    "idReferido": "123e4567-e89b-12d3-a456-426614174004",
    "idSocio": "123e4567-e89b-12d3-a456-426614174004",
    "monto": 150.50,
    "estado": "pendiente",
    "fechaEvento": "2025-09-09T20:00:00Z"
}
```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerEventosSocioQuery  
- **Endpoint:** GET `/eventos/{idSocio}`  
- **Response (200):**
```json
{
  "idSocio": "uuid",
  "eventos": [
    {
      "idEvento": "uuid",
      "idReferido": "123e4567-e89b-12d3-a456-426614174004",
      "monto": 150.50,
      "fechaEvento": "2025-09-09T20:00:00Z",
      "estado": "pagado"
      "ganancia": 10.0
    },
    ...
  ]
}
```

### Evento publicado

- **Nombre:** EventoRegistrado  
- **Estructura:**
```json
{
    "tipoEvento": "venta_creada",
    "idReferido": "123e4567-e89b-12d3-a456-426614174004",
    "idSocio": "123e4567-e89b-12d3-a456-426614174004",
    "monto": 150.50,
    "estado": "pendiente",
    "fechaEvento": "2025-09-09T20:00:00Z"
}
```
- **Tópico Pulsar:** `eventos-tracking`

***

# Microservicio 2: Seguimiento de Referidos

### Responsabilidades

- Escuchar eventos `EventoRegistrado` de tipo registroUsuario o compra.
- Crear enlaces únicos para referidos.
- Rastrear acciones y confirmar ventas referidas.
- Publicar eventos de referido generado y venta confirmada.
- Consultar referidos de un embajador.

### Comando

- **Nombre:** GenerarReferidoCommand  
- **Endpoint:** POST `/referidos`  
- **Request:**
```json
{
  "idUsuario": "uuid",
  "tipoAccion": "registro | compra",
  "detalleAccion": "string opcional"
}
```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerReferidosPorUsuarioQuery  
- **Endpoint:** GET `/referidos/{idUsuario}`  
- **Response (200):**
```json
{
  "idUsuario": "uuid",
  "referidos": [
    {
      "idReferido": "uuid",
      "tipoAccion": "registro | compra",
      "fecha": "2025-09-09T20:00:00Z",
      "detalleAccion": "string"
    },
    ...
  ]
}
```

### Eventos publicados

- **ReferidoGenerado**
```json
{
  "idReferido": "uuid",
  "idUsuario": "uuid",
  "tipoAccion": "registro | compra",
  "fechaAccion": "2025-09-09T20:00:00Z",
  "detalleAccion": "string opcional"
}
```

- **VentaReferidaConfirmada**
```json
{
  "idVenta": "uuid",
  "idReferido": "uuid",
  "idUsuario": "uuid",
  "valorVenta": 123.45,
  "producto": "string",
  "fechaVenta": "2025-09-09T20:00:00Z"
}
```
- **Tópico Pulsar:** `comandos-referidos`

### Suscripciones

- Escucha `EventoRegistrado` (tópico `comandos-eventos`).

***

# Microservicio 3: Procesamiento de Pagos

### Responsabilidades

- Procesar pagos solicitados basados en ventas referidas.
- Consultar estados de pago.
- Publicar eventos de pago solicitado, completado o rechazado.

### Comando

- **Nombre:** SolicitarPagoCommand  
- **Endpoint:** POST `/pagos`  
- **Request:**
```json
{
  "idReferencia": "uuid", // Ejemplo: idVenta
  "idUsuario": "uuid",
  "monto": 123.45,
  "divisa": "USD",
  "metodoPago": "string"
}
```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerEstadoPagoQuery  
- **Endpoint:** GET `/pagos/{idPago}`  
- **Response (200):**
```json
{
  "idPago": "uuid",
  "idUsuario": "uuid",
  "monto": 123.45,
  "divisa": "USD",
  "estado": "solicitado | completado | rechazado",
  "fechaSolicitud": "2025-09-09T20:00:00Z",
  "fechaProcesamiento": "2025-09-10T12:00:00Z"
}
```

### Eventos publicados

- **PagoSolicitado**
```json
{
  "idPago": "uuid",
  "idReferencia": "uuid",
  "idUsuario": "uuid",
  "monto": 123.45,
  "divisa": "USD",
  "metodoPago": "string",
  "fechaSolicitud": "2025-09-09T20:00:00Z"
}
```

- **PagoCompletado**
```json
{
  "idPago": "uuid",
  "estado": "completado",
  "fechaProcesamiento": "2025-09-10T12:00:00Z"
}
```

- **PagoRechazado**
```json
{
  "idPago": "uuid",
  "estado": "rechazado",
  "fechaProcesamiento": "2025-09-10T12:00:00Z",
  "razon": "string"
}
```
- **Tópico Pulsar:** `pagos`

### Suscripciones

- Escucha `VentaReferidaConfirmada` (tópico `comandos-referidos`).

***

# Microservicio 4: Notificaciones (actualizado)

### Responsabilidades

- Escuchar eventos clave para enviar comunicaciones (correo, SMS, push).
- Registrar y consultar el historial y estado de las notificaciones enviadas.
- Publicar evento de seguimiento cuando una notificación es enviada correctamente.

***

### Comando

- **Nombre:** EnviarNotificacionCommand  
- **Endpoint:** POST `/notificaciones`  
- **Request:**
```json
{
  "idUsuario": "uuid",
  "tipo": "bienvenida | venta_confirmada | pago_actualizado",
  "mensaje": "string",
  "canal": "email | sms | push"
}
```
- **Response:** HTTP 202 Accepted

***

### Consulta

- **Nombre:** ObtenerNotificacionesUsuarioQuery  
- **Endpoint:** GET `/notificaciones/{idUsuario}`  
- **Response (200):**
```json
{
  "idUsuario": "uuid",
  "notificaciones": [
    {
      "idNotificacion": "uuid",
      "tipo": "string",
      "mensaje": "string",
      "fechaEnvio": "2025-09-09T20:00:00Z",
      "estado": "enviado | error"
    }
  ]
}
```

***

### Evento publicado

- **Nombre:** `NotificacionEnviada`  
- **Estructura del Evento:**
```json
{
  "idNotificacion": "uuid",
  "idUsuario": "uuid",
  "tipo": "bienvenida | venta_confirmada | pago_actualizado",
  "mensaje": "string",
  "canal": "email | sms | push",
  "fechaEnvio": "2025-09-09T20:01:00Z",
  "estado": "enviado | error",
  "detalleError": "string opcional en caso de fallo"
}
```
- **Tópico Pulsar:** `comandos-notificaciones`

***

### Suscripciones

- Escucha los siguientes eventos:
  - `EventoRegistrado` (registroUsuario, compra)
  - `VentaReferidaConfirmada`
  - `PagoCompletado`
  - `PagoRechazado`
