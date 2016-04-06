#Transcripción de la segunda entrevista

### 1. ¿Cómo hace el dueño de un Couch para ver las reservas de un determinado Couch?
Entro al detalle de un Couch, si ese Couch lo subí yo me aparece un botón que dice "ver mis reservas" para ese Couch.


### 2. ¿Las puede ver el dueño del Couch nada más?
Si.


### 3. ¿Es decir que en la búsqueda, un usuario puede ver sus propios Couchs?
Si. Yo entro al sitio, me logueo y veo todos los Couch. Cuando entro a uno mío veo todo el detalle de ese Couch, pero además al ser mío me aparece un botón de "ver las reservas". Si al detalle de ese Couch entra un usuario que no es el que subió ese Couch, no va a poder ver las reservas que se hicieron.


### 4. ¿Como usuario, cómo hago para ver los Couchs de los que soy dueño?¿Hay algún lugar donde se listen mis Couchs?
Los busco. Hay un buscador general. No hay para ver los míos solos. A mi lo que me interesa filtrar es por varios criterios de búsqueda. Por esos criterios yo buscaré mi Couch.


### 5. Como usuario, si yo reservé, ¿dónde veo mis reservas?
Cada usuario tiene que tener un botón que diga "ver mis reservas", y en ese "ver mis reservas" tiene que aparecer el estado en que se encuentra la reserva.


### 6. Los estados de una reserva pueden ser Pendiente, Rechzada, Confirmada y Finalizada.
Si, exacto.


### 7. ¿Los estados van a ser cargados por el administrador?
No es necesario tener un ABM de estados.


### 8. ¿Pendiente y Confirmada son a futuro?
No, _Confirmada_ y _En Curso_ sería el mismo estado. Lo estados serían Pendiente, Confirmada, Rechazada y Finalizada.


### 9. Y si, por ejemplo, yo pido reserva para un día y el dueño no entra al sitio hasta el día siguiente, ¿esa reserva pasa a estar _Finalizada_ o _Rechazda_?

No, quedó pendiente.


### 10. ¿Aunque haya pasado la fecha?
Si, no importa, queda pendiente.


### 11. ¿Es decir que no finaliza sola?
No. Además, si el dueño acepta una reserva, todas las otras reservas para ese Couch que estén en el período de tiempo de esa reseva quedan _Rechazadas_, eso sí es automático. Podría agregarse un estado más para el caso de que no llegue a contestar el dueño, que podría ser _Vencida_.


### 12. ¿Se puede cancelar una reserva? ¿Del lado del cliente o del dueño del Couch?
No, una vez aceptada una reserva no se puede cambiar. Si se llega a cambiar esto, lo vemos más adelante.


### 13. Cuando un viajante va a reservar, ¿se reserva en el rango de fechas en que está disponible el Couch?
Cuando un dueño sube un Couch, no le pone fechas.


### 14. Entonces al viajante que quiere hacer una reserva entre un rango de fechas, ¿Le va a avisar si es que está ocupado?
Si.



### 15. Y en ese caso, ¿Le aviso en qué fechas está ocupada?
No, solo se avisa que está ocupado. Para que sea más simple, el dueño se encargará de rechazar las reservas, o si se pasa la fecha, quedará vencida. Pero el sistema no informa que esa fecha ya no está disponible. Y que no se permita reservar para fechas pasadas. Es decir, un usuario reserva y después más adelante el dueño del Couch elije si confirma o rechaza el pedido de reserva, pero es importante que cuando se acepta una reserva todos los demás pedidos de reserva para esa fechas se rechazen automáticamente. En el momento que el dueño de un Couch acepta una reserva, se tiene que mostrar un listado de todas las reservas que quedaron rechazadas.


### 16. ¿Eso es un mensaje de tipo warning avisando que al aceptar esa reserva se rechazarán otras? ¿O sólo es un aviso después de que se aceptó una reserva?

Un aviso.


### 17. En la entrevista pasada se dijo que no se puede eliminar un Couch si tiene reservas a futuro. Pero el administrador, ¿Lo puede eliminar por más que tenga reservas a futuro?

Si lo elimina un administrador, lo puede eliminar cuando quiera. Se hace una baja lógica de ese Couch y todas las reservas apuntadas a ese Couch pasan a apuntar a nulo.


### 18. ¿Esas reservas hay que borrarlas?
No. Además, cuando se listen esas reservás se va a mostrar como _"reservaste para un hospedaje borrado"_. Se tiene que tener la opción de Despublicar o Eliminar. El "Despublicar" no afecta a las reservas hechas, lo único que cambia es que en el listado de Couchs disponibles no va a aparecer más.


### 19. Ahí se genera un problema. Si el dueño de un Couch quiere ver su Couch lo hace a través de una búsqueda. Si el Couch está despublicado no lo va a poder encontrar.

Es verdad. Bueno, en ese caso el dueño va a poder verlo igual en los resultados de búsqueda.


### 20. Si el Couch está despublicado, ¿Sigue apareciendo en sus reservas? ¿O a los viajantes les va a aparecer el mensaje de _"este Couch fue borrado"_?

No, la reserva sigue existiendo igual. Con respecto al "Eliminar": si el Couch tiene reservas confirmadas y la fecha de fin de las reservas ya pasó (Finalizadas), se hace una baja física del Couch; si tiene reservas confirmadas pero no finalizadas, el Couch se despublica pero no se elimina.


### 21. En ese caso, ¿Hay que avisarle al usuario que el Couch se despublicó pero no se borró?
Si, se le avisa. Una vez que las reservas que estaban confirmadas pasan a estar finalizadas va a poder borrar el Couch.


### 22. Si hay alguna resrva en estado "En curso", ¿Se puede eliminar el Couch?
No hay estado _En curso_, la reserva pasa de estado _Confirmado_ a _Finalizado_.


### 23. Entonces, ¿La única forma de eliminar es que esten todas las reservas finalizadas?
Si.


### 24. El paso de una reserva de "Confirmado" a "Finalizado", lo hace el dueño del Couch o es autmático?
No, una vez que pasa esa fecha la reserva pasa automáticamente a estar finalizada.


### 25. Es decir que todos los días a las 12 pm el sistema tiene que pasar las reservas que terminan ese día de _Confirmada_ a _Finalzada_.
Exactamente.


### 26. Si pasa a _Finalizada_, ¿Debe notificarse al dueño y al que reservó así se califican entre sí?
No, solamente se envía una notificación a las partes cuando se confirma una reserva, ahí se mandan los datos de contacto. La puntuación no es obligatoria y se habilita una vez finalizada una reserva.


### 27. ¿Hay alguna forma de notificación a los usuarios?
Cuando se confirma una reserva yo quiero que se mande un mail a las partes con los datos cruzados.


### 28. ¿No hay un sistema de notificación interno en la página?
No.


### 29. ¿En qué situaciones es necesario enviar un email a un usuario?
Solamente cuando se confirma una reserva y se envían los datos de contacto entre un hospedador y un viajante.