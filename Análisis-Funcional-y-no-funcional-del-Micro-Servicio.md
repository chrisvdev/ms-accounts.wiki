| Id  | Nombre del requisito                                           | Tipo         |
| --- | -------------------------------------------------------------- | ------------ |
| 0   | registro de nuevos usuarios                                    | Funcional    |
| 1   | validar usuarios                                               | Funcional    |
| 2   | modificación de usuarios                                       | Funcional    |
| 3   | eliminación de usuarios                                        | Funcional    |
| 4   | consultar datos de los usuarios                                | Funcional    |
| 5   | consultar si un usuario existe y la contraseña sea la correcta | Funcional    |
| 6   | no demorar mas de 1.5s en el requisito 5                       | No Funcional |
| 7   | no demorar mas de 3s en el requisito 0                         | No Funcional |
| 8   | no demorar mas de 1s en el requisito 1                         | No Funcional |
| 9   | no demorar mas de 3s en el requisito 2                         | No Funcional |
| 10  | no demorar mas de 1.5s en el requisito 3                       | No Funcional |
| 11  | no demorar mas de 2s en el requisito 4                         | No Funcional |
| 12  | el trafico de datos debe estar protegido                       | No Funcional |
| 13  | los datos almacenados por el MS deben estar protegidos         | No Funcional |
| 14  | los datos almacenados por el MS no deben ser eliminados        | No Funcional |
| 15  | todas las peticiones al MS deben ser registradas               | No Funcional |
| 16  | debe contemplar un aumento de registros                        | No Funcional |
| 17  | debe contemplar la modificación de campos de los registros     | No Funcional |
| 18  | debe contemplar un alto trafico de peticiones al MS            | No Funcional |
| 19  | se debe garantizar la disponibilidad del MS 24/7               | No Funcional |
| 20  | debe tener una documentación clara y detallada                 | No Funcional |

```
A tener en cuenta: Los valores usados para el análisis son totalmente arbitrarios debido a que no se cuenta con un análisis de los requisitos del sistema
```

## Funcionales

### 0) Registro de nuevos usuarios

- Actores: Otros MS del sistema, Clientes o APIs externas a traves del GateWay
- Descripción: El MS se encarga de registrar un nuevo usuario. El usuario debe tener un nombre completo, correo y contraseña.
- Prioridad: alta
- Criterios de aceptación: El MS debe registrar un nuevo usuario
- Criterios de rechazo: El MS no debe registrar un nuevo usuario si ya esta registrado, o si no cumple con los requisitos de registro.

### 1) Validar usuarios

- Actores: Otros MS del sistema, Clientes o APIs externas a traves del GateWay
- Descripción: El MS se encarga de validar un usuario. El usuario debe tener un nombre completo, correo y contraseña.
- Prioridad: alta
- Criterios de aceptación: El MS debe validar un usuario
- Criterios de rechazo: El MS no debe validar un usuario si no cumple con los requisitos de validación.

### 2) Modificación de usuarios

- Actores: Otros MS del sistema, Clientes o APIs externas a traves del GateWay
- Descripción: El MS se encarga de modificar un usuario. El usuario debe estar autenticado o MS o API estar identificados, debe el id del usuario, debe pasar que dato quiere modificar y el nuevo valor.
- Prioridad: alta
- Criterios de aceptación: El MS debe modificar un usuario
- Criterios de rechazo: El MS no debe modificar un usuario si no cumple con los requisitos de modificación.

### 3) Eliminación de usuarios

- Actores: Otros MS del sistema, Clientes o APIs externas a traves del GateWay
- Descripción: El MS se encarga de eliminar un usuario. El usuario debe estar autenticado o MS o API estar identificados, debe el id del usuario.
- Prioridad: alta
- Criterios de aceptación: El MS debe eliminar un usuario
- Criterios de rechazo: El MS no debe eliminar un usuario si no cumple con los requisitos de eliminación.

### 4) Consultar datos de los usuarios

- Actores: Otros MS del sistema, Clientes o APIs externas a traves del GateWay
- Descripción: El MS se encarga de entregar los datos de un usuario. El usuario debe estar autenticado o MS o API estar identificados, debe el id del usuario.
- Prioridad: alta
- Criterios de aceptación: El MS debe entregar los datos de un usuario
- Criterios de rechazo: El MS no debe entregar los datos de un usuario si no cumple con los requisitos de consulta.

### 5) Consultar si un usuario existe y la contraseña sea la correcta

- Actores: Otros MS del sistema, Clientes o APIs externas a traves del GateWay
- Descripción: El MS se encarga de validar si un usuario existe y la contraseña sea la correcta. El usuario debe tener correo y contraseña, lo mismo para el MS o API pero estos últimos deben estar identificados.
- Prioridad: alta
- Criterios de aceptación: El MS debe validar si un usuario existe y la contraseña sea la correcta
- Criterios de rechazo: El MS no debe validar si un usuario existe y la contraseña sea la correcta si no cumple con los requisitos de validación.

## No Funcionales

### 6) No demorar mas de 1.5s en el requisito 5

- Descripción: El MS no demorar mas de 1.5s en responder a una petición de consulta de datos de usuario y contraseña.
- Prioridad: Media
- Criterios de aceptación: El MS no demore mas de 1.5s en responder la petición
- Criterios de rechazo: El MS demora mas de 1.5s en responder la petición, El MS no responda a la petición.

### 7) No demorar mas de 3s en el requisito 0

- Descripción: El MS no demorar mas de 3s en responder a una petición de registro de usuario.
- Prioridad: Media
- Criterios de aceptación: El MS no demore mas de 3s en responder la petición
- Criterios de rechazo: El MS demora mas de 3s en responder la petición, El MS no responda a la petición.

### 8) No demorar mas de 1s en el requisito 1

- Descripción: El MS no demorar mas de 1s en responder a una petición de validación de usuario.
- Prioridad: Media
- Criterios de aceptación: El MS no demore mas de 1s en responder la petición
- Criterios de rechazo: El MS demora mas de 1s en responder la petición, El MS no responda a la petición.

### 9) No demorar mas de 3s en el requisito 2

- Descripción: El MS no demorar mas de 3s en responder a una petición de modificación de usuario.
- Prioridad: Media
- Criterios de aceptación: El MS no demore mas de 3s en responder la petición
- Criterios de rechazo: El MS demora mas de 3s en responder la petición, El MS no responda a la petición.

### 10) No demorar mas de 1.5s en el requisito 3

- Descripción: El MS no demorar mas de 1.5s en responder a una petición de eliminación de usuario.
- Prioridad: Media
- Criterios de aceptación: El MS no demore mas de 1.5s en responder la petición
- Criterios de rechazo: El MS demora mas de 1.5s en responder la petición, El MS no responda a la petición.

### 11) No demorar mas de 2s en el requisito 4

- Descripción: El MS no demorar mas de 2s en responder a una petición de consulta de datos de usuario y contraseña.
- Prioridad: Media
- Criterios de aceptación: El MS no demore mas de 2s en responder la petición
- Criterios de rechazo: El MS demora mas de 2s en responder la petición, El MS no responda a la petición.

### 12) El trafico de datos debe estar protegido

- Descripción: El MS debe proteger el trafico de datos.
- Prioridad: Alta
- Criterios de aceptación: El MS debe proteger el trafico de datos
- Criterios de rechazo: El MS no debe proteger el trafico de datos

### 13) Los datos almacenados por el MS deben estar protegidos

- Descripción: El MS debe proteger los datos almacenados por el MS.
- Prioridad: Alta
- Criterios de aceptación: El MS debe proteger los datos almacenados por el MS
- Criterios de rechazo: El MS no debe proteger los datos almacenados por el MS

### 14) Los datos almacenados por el MS no deben ser eliminados

- Descripción: El MS no debe eliminar los datos almacenados por el MS.
- Prioridad: Alta
- Criterios de aceptación: El MS no debe eliminar los datos almacenados por el MS
- Criterios de rechazo: El MS elimina los datos almacenados por el MS

### 15) Todas las peticiones al MS deben ser registradas

- Descripción: El MS debe registrar todas las peticiones al MS.
- Prioridad: Alta
- Criterios de aceptación: El MS debe registrar todas las peticiones al MS
- Criterios de rechazo: El MS no debe registrar todas las peticiones al MS

### 16) Debe contemplar un aumento de registros

- Descripción: El MS permitir el aumento de registros sin comprometer la disponibilidad, escalabidad, rendimiento o robustez.
- Prioridad: Alta
- Criterios de aceptación: El MS debe permitir el aumento de registros sin comprometer la disponibilidad, escalabidad, rendimiento o robustez
- Criterios de rechazo: El MS no debe permitir el aumento de registros sin comprometer la disponibilidad, escalabidad, rendimiento o robustez

### 17) Debe contemplar la modificación de campos de los registros

- Descripción: El MS permitir la modificación de campos de los registros sin comprometer la disponibilidad, escalabidad, rendimiento o robustez.
- Prioridad: Alta
- Criterios de aceptación: El MS debe permitir la modificación de campos de los registros sin comprometer la disponibilidad, escalabidad, rendimiento o robustez
- Criterios de rechazo: El MS no debe permitir la modificación de campos de los registros sin comprometer la disponibilidad, escalabidad, rendimiento o robustez

### 18) Debe contemplar un alto trafico de peticiones al MS

- Descripción: El MS debe permitir un alto trafico de peticiones al MS sin comprometer la disponibilidad, rendimiento o robustez.
- Prioridad: Media
- Criterios de aceptación: El MS debe permitir un alto trafico de peticiones al MS sin comprometer la disponibilidad, rendimiento o robustez
- Criterios de rechazo: El MS no debe permitir un alto trafico de peticiones al MS sin comprometer la disponibilidad, rendimiento o robustez

### 19) Se debe garantizar la disponibilidad del MS 24/7

- Descripción: El MS debe garantizar la disponibilidad del MS 24/7.
- Prioridad: Media
- Criterios de aceptación: El MS debe garantizar la disponibilidad del MS 24/7
- Criterios de rechazo: El MS no debe garantizar la disponibilidad del MS 24/7

### 20) Debe tener una documentación clara y detallada

- Descripción: El MS debe tener una documentación clara y detallada.
- Prioridad: Baja
- Criterios de aceptación: El MS debe tener una documentación clara y detallada
- Criterios de rechazo: El MS no debe tener una documentación clara y detallada




