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
    "idEvento": "uuid",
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
- **Endpoint:** POST `{idSocio}/referidos`  
- **Request:**
```json
{   
    "idEvento": "uuid",
    "tipoEvento": "venta_creada",
    "idReferido": "123e4567-e89b-12d3-a456-426614174004",
    "monto": 150.50,
    "estado": "pendiente",
    "fechaEvento": "2025-09-09T20:00:00Z"
}
```
- **Response:** HTTP 202 Accepted

### Consulta

- **Nombre:** ObtenerReferidosPorUsuarioQuery  
- **Endpoint:** GET `/referidos/{idSocio}`  
- **Response (200):**
```json
{
  "idSocio": "uuid",
  "referidos": [
    {  
      "idEvento": "uuid",
      "idReferido": "uuid",
      "tipoEvento": "venta_creada",
      "monto": 150.50,
      "estado": "pendiente",
      "fechaEvento": "2025-09-09T20:00:00Z",
    },
    ...
  ]
}
```

### Eventos publicados


- **VentaReferidaConfirmada**
```json
{
  "idEvento": "uuid",
  "idSocio": "uuid",
  "monto": 123.45,
  "fechaEvento": "2025-09-09T20:00:00Z"
}
```

- **VentaReferidaRechazada*
```json
{
  "idEvento": "uuid",
}
```

- **Tópico Pulsar Confirmación:** `eventos-referido-confirmado`
- **Tópico Pulsar:** `eventos-referido-rechazado`

### Suscripciones

- Escucha `EventoRegistrado` (tópico `eventos-tracking`).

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
  "idEvento": "uuid",
  "idSocio": "uuid",
  "monto": 123.45,
  "fechaEvento": "2025-09-09T20:00:00Z"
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
  "idSocio": "uuid",
  "pago": 123.45,
  "estado": "solicitado | completado | rechazado",
  "fechaPago": "2025-09-09T20:00:00Z",
}
```

### Eventos publicados

- **PagoCompletado**
```json
{
  "idPago": "uuid",
  "idEvento": "uuid",
  "idSocio": "uuid",
  "monto": 123.45,
  "estado": "solicitado | completado | rechazado",
  "fechaPago": "2025-09-09T20:00:00Z"
}
```

- **Tópico Pulsar:** `eventos-pago`

### Suscripciones

- Escucha `VentaReferidaConfirmada` (tópico `eventos-referido-confirmado`).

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
  "idSocio": "uuid",
  "notificaciones":[
{},{}]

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
  "mensaje": "str",
  "canal":"str"
}
```
- **Tópico Pulsar:** `comandos-notificaciones`

***

### Suscripciones

- Escucha los siguientes eventos:
  - `eventos-referidos-rechazado`
  - `eventos-pagos`

