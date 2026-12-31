# Aclarar llegadas y refresco del dashboard LocalDemo

El operador necesita saber si la llegada se confirmó y si los datos que está viendo siguen vigentes. La ETA puede coincidir con el momento de llegada o quedar antes o después. Una respuesta tardía también puede mostrar un incidente que la API ya resolvió.

- Mostrar por separado la llegada confirmada y la estimación del recorrido.
- Refrescar Cola, Panel y Mapa sin superponer lecturas periódicas de la misma consulta.
- Separar el rechazo de una transición del resultado de volver a leer el turno.

El contrato HTTP vigente aporta el estado del turno y el código `INVALID_TRANSITION`. Este cambio usa esos datos y conserva la llegada calculada del viaje manual de LocalDemo.

Seguimiento en [#72](https://github.com/agustinvallante/ZafraFlow/issues/72) y [#75](https://github.com/agustinvallante/ZafraFlow/issues/75). Las pruebas por último cupo y canal ficticio amplían la evidencia de [#12](https://github.com/agustinvallante/ZafraFlow/issues/12), [#42](https://github.com/agustinvallante/ZafraFlow/issues/42) y [#111](https://github.com/agustinvallante/ZafraFlow/issues/111).
