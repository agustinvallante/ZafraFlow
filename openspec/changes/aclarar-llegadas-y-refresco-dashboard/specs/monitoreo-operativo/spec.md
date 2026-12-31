# Delta: Monitoreo operativo

## ADDED Requirements

### Requirement: Hora de llegada confirmada en el mapa

El mapa SHALL mostrar la llegada confirmada cuando ZafraFlow API informa el estado operativo correspondiente. Cuando falte el instante de llegada, el detalle SHALL indicar que la hora quedó sin registrar. La hora estimada MUST NOT presentarse como hora efectiva ni determinar cuál de varios camiones llegó último. Los viajes manuales SHALL conservar su hora calculada en la simulación.

#### Scenario: Llegada confirmada sin hora efectiva

- **GIVEN** un camión con una llegada estimada y sin hora efectiva informada
- **WHEN** la API confirma el estado `EN_ESPERA`
- **THEN** el mapa muestra llegada confirmada, el detalle indica que la hora quedó sin registrar y su pie sólo describe la posición como estimada

#### Scenario: Varios camiones llegaron sin hora informada

- **GIVEN** varios camiones llegados y al menos uno sin hora efectiva
- **WHEN** el mapa muestra el aviso de llegada en el ingenio
- **THEN** lo muestra como un total sin atribuir la última llegada a una patente

### Requirement: Refresco vigente de las vistas de turnos

Cola, Panel y Mapa SHALL omitir una lectura periódica cuando todavía esté pendiente otra lectura de la misma consulta. La Cola SHALL refrescar con los filtros vigentes cuando termina una acción. El dashboard MUST NOT aplicar resultados de una consulta invalidada por un cambio de contexto. Ante un error de refresco, SHALL conservar y señalar la última lectura válida de ese mismo contexto cuando exista.

#### Scenario: Una consulta tarda más que el intervalo de refresco

- **GIVEN** una lectura periódica de turnos pendiente
- **WHEN** llega el siguiente intervalo de la misma consulta
- **THEN** el dashboard espera la lectura en curso y aplica su resultado vigente al recibirlo

#### Scenario: El operador cambia el filtro mientras se guarda una transición

- **GIVEN** una transición sin respuesta y una Cola que ya muestra un filtro nuevo
- **WHEN** termina la transición
- **THEN** la Cola consulta con el filtro nuevo y conserva el resultado de ese filtro hasta obtener una lectura válida

### Requirement: Rechazo de transición y recuperación del detalle

Cuando la API devuelve `INVALID_TRANSITION`, el dashboard SHALL informar que el estado del turno impide la acción y SHALL volver a consultar el estado. SHALL distinguir el rechazo de un fallo de lectura posterior. Si ya mostró un detalle válido, SHALL conservarlo con un aviso de desactualización durante la recuperación de la lectura.

#### Scenario: El detalle falla después del rechazo

- **GIVEN** un detalle visible y una transición rechazada con `INVALID_TRANSITION`
- **WHEN** falla el refresco del detalle
- **THEN** el rechazo sigue visible, el detalle queda marcado como desactualizado y una lectura exitosa posterior retira ese aviso
