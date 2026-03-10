| Código | Nombre | Prioridad | Responsable |
|------|------|-----------|-------------|
| [HU001](#hu001) | Visualizar lista de eventos | Alta | @EstebanDiaz |
| [HU002](#hu002) | Ver detalle de evento | Alta | @RubenAcosta |
| [HU003](#hu003) | Seleccionar zona del evento | Alta | @EstebanDiaz |
| [HU004](#hu004) | Seleccionar número de entradas | Alta | @RubenAcosta |
| [HU005](#hu005) | Reservar entradas | Alta | @EstebanDiaz |
| [HU006](#hu006) | Liberación automática de reservas | Media | @RubenAcosta |
| [HU007](#hu007) | Comprar entradas | Alta | @EstebanDiaz |
| [HU008](#hu008) | Comprar entradas para múltiples eventos | Media | @RubenAcosta |
| [HU009](#hu009) | Ver historial de compras | Media | @EstebanDiaz |
| [HU010](#hu010) | Buscar eventos | Media | @RubenAcosta |
| [HU011](#hu011) | Filtrar eventos por fecha | Baja | @EstebanDiaz |
| [HU012](#hu012) | Ver disponibilidad de asientos por zona | Media | @RubenAcosta |
| [HU013](#hu013) | Cancelar una reserva de entradas | Media | @EstebanDiaz |
| [HU014](#hu014) | Recordatorio de reserva próxima a vencer | Baja | @RubenAcosta |
| [HU015](#hu015) | Ver resumen antes de pagar | Alta | @EstebanDiaz |


---
| Campo | Descripción |
|------|-------------|
| Identificador | HU001 |
| Nombre | Visualizar lista de eventos |
| Descripción | Como usuario quiero visualizar una lista de eventos disponibles para conocer los conciertos y espectáculos a los que puedo asistir. |
| Criterios de aceptación | 1. Mostrar título, lugar, fecha y precio base.<br>2. Ordenar eventos por fecha.<br>3. Mostrar mensaje si no hay eventos.<br>4. Permitir acceder al detalle del evento.<br>5. Actualizar lista automáticamente al agregar eventos. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU002 |
| Nombre | Ver detalle de evento |
| Descripción | Como usuario quiero visualizar el detalle de un evento para conocer su información completa antes de comprar entradas. |
| Criterios de aceptación | 1. Mostrar título, lugar, fecha y costo.<br>2. Mostrar 3 zonas disponibles.<br>3. Cada zona debe mostrar precio y disponibilidad.<br>4. Permitir seleccionar zona.<br>5. Mostrar error si el evento no existe. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU003 |
| Nombre | Seleccionar zona del evento |
| Descripción | Como usuario quiero seleccionar una zona específica del evento para elegir el tipo de asiento y su precio. |
| Criterios de aceptación | 1. Mostrar 3 zonas disponibles.<br>2. Mostrar precio y asientos disponibles.<br>3. Permitir seleccionar solo una zona.<br>4. Bloquear zonas sin disponibilidad.<br>5. Actualizar disponibilidad en tiempo real. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU004 |
| Nombre | Seleccionar número de entradas |
| Descripción | Como usuario quiero seleccionar la cantidad de entradas que deseo comprar para asistir al evento con otras personas. |
| Criterios de aceptación | 1. Permitir elegir cantidad de entradas.<br>2. No superar las disponibles.<br>3. Mostrar costo total.<br>4. Mostrar error si cantidad es inválida.<br>5. Permitir modificar antes de confirmar. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU005 |
| Nombre | Reservar entradas |
| Descripción | Como usuario quiero reservar entradas para asegurar mi lugar mientras realizo el pago. |
| Criterios de aceptación | 1. Reservar por máximo 24 horas.<br>2. Marcar entradas como no disponibles.<br>3. Enviar confirmación de reserva.<br>4. Mostrar tiempo restante.<br>5. Notificar errores al usuario. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU006 |
| Nombre | Liberación automática de reservas |
| Descripción | Como usuario quiero que las entradas reservadas que no hayan sido pagadas dentro del tiempo límite se liberen automáticamente para que vuelvan a estar disponibles para otros usuarios. |
| Criterios de aceptación | 1. Expirar reservas después de 24 horas.<br>2. Volver a poner entradas disponibles.<br>3. Actualizar disponibilidad del evento.<br>4. Notificar expiración.<br>5. Ejecutarse automáticamente. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU007 |
| Nombre | Comprar entradas |
| Descripción | Como usuario quiero comprar entradas para confirmar mi asistencia al evento. |
| Criterios de aceptación | 1. Comprar entradas reservadas.<br>2. Registrar evento, zona, cantidad y precio.<br>3. Generar comprobante de compra.<br>4. Marcar entradas como vendidas.<br>5. Notificar errores. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU008 |
| Nombre | Comprar entradas para múltiples eventos |
| Descripción | Como usuario quiero comprar entradas para diferentes eventos en una misma sesión para ahorrar tiempo. |
| Criterios de aceptación | 1. Seleccionar eventos con fechas distintas.<br>2. Agregar eventos al carrito.<br>3. Mostrar total de compra.<br>4. Permitir eliminar eventos del carrito.<br>5. Confirmar compra después del pago. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU009 |
| Nombre | Ver historial de compras |
| Descripción | Como usuario quiero visualizar el historial de mis compras para consultar los eventos a los que asistiré. |
| Criterios de aceptación | 1. Mostrar lista de compras.<br>2. Incluir evento, fecha, zona y entradas.<br>3. Permitir ver detalles.<br>4. Mostrar mensaje si no hay compras.<br>5. Asociar historial a la cuenta. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU010 |
| Nombre | Buscar eventos |
| Descripción | Como usuario quiero buscar eventos por nombre o lugar para encontrarlos rápidamente. |
| Criterios de aceptación | 1. Buscar por título.<br>2. Buscar por lugar.<br>3. Mostrar coincidencias.<br>4. Mostrar mensaje si no hay resultados.<br>5. Permitir acceder al detalle. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU011 |
| Nombre | Filtrar eventos por fecha |
| Descripción | Como usuario quiero filtrar eventos por fecha para encontrar fácilmente los que se realizan en días disponibles. |
| Criterios de aceptación | 1. Filtrar por fecha específica.<br>2. Permitir rango de fechas.<br>3. Mostrar mensaje si no hay eventos.<br>4. Permitir volver a ver todos los eventos. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU012 |
| Nombre | Ver disponibilidad de asientos por zona |
| Descripción | Como usuario quiero ver cuántos asientos quedan disponibles en cada zona para decidir cuál comprar. |
| Criterios de aceptación | 1. Mostrar las 3 zonas.<br>2. Mostrar cantidad aproximada de asientos.<br>3. Mostrar precio por zona.<br>4. Indicar cuando una zona esté llena. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU013 |
| Nombre | Cancelar una reserva de entradas |
| Descripción | Como usuario quiero cancelar una reserva de entradas si ya no puedo asistir al evento. |
| Criterios de aceptación | 1. Permitir cancelar reserva.<br>2. Pedir confirmación.<br>3. Mostrar mensaje de cancelación.<br>4. Liberar entradas para otros usuarios. |
| Autor | @EstebanDiaz |

| Campo | Descripción |
|------|-------------|
| Identificador | HU014 |
| Nombre | Recordatorio de reserva próxima a vencer |
| Descripción | Como usuario quiero recibir un recordatorio cuando mi reserva esté por vencer. |
| Criterios de aceptación | 1. Enviar aviso antes de vencer.<br>2. Mostrar tiempo restante.<br>3. Recordar completar compra.<br>4. No enviar recordatorio si ya se pagó. |
| Autor | @RubenAcosta |

| Campo | Descripción |
|------|-------------|
| Identificador | HU015 |
| Nombre | Ver resumen antes de pagar |
| Descripción | Como usuario quiero ver un resumen de mi compra antes de pagar para verificar la información. |
| Criterios de aceptación | 1. Mostrar evento, zona y cantidad.<br>2. Mostrar precio total.<br>3. Permitir volver atrás para modificar datos. |
| Autor | @EstebanDiaz |