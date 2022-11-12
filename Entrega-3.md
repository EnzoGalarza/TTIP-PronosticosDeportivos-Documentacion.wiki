# Diagrama de casos de uso:
![image](https://user-images.githubusercontent.com/42482452/201453048-ea5e6e5b-eee6-4e75-9d15-b96c4b0852b3.png)

## Visualizar torneo
El usuario ingresa a la pantalla Mis torneos y visualiza uno de los torneos que se muestran en la lista. Una vez que ingresa al torneo, puede ver los datos que conforman la tabla de posiciones. 
Los datos que se pueden consultar en la tabla de posiciones de un torneo son:
* Puntaje: Son los puntos que obtiene el usuario a medida que va acertando pronósticos. Los mismos dependen de los criterios seleccionados al crear el torneo.
* Cantidad de aciertos: Es la cantidad de veces que el pronóstico del usuario se corresponde con alguno de los criterios seleccionados. Es decir, si un pronóstico coincide con dos criterios, se suman dos aciertos.
* Pronósticos evaluados: Es la cantidad de pronósticos totales del usuario que fueron evaluados en el torneo.
* Porcentaje de aciertos: Es el porcentaje de aciertos en relación a los criterios del torneo. Para obtener el 100% de aciertos, se deben acertar a todos los criterios en todos los pronósticos.

## Invitar usuarios a un torneo
El usuario selecciona un torneo e invita a otros usuarios. Los usuarios deben estar registrados en la aplicación para poder ser invitados a un torneo. Cuando un usuario invita a otro a un torneo, a este último le llega un email avisándole que fue invitado. Si un usuario ya se encuentra participando del torneo, este no puede volver a ser invitado al mismo.

## Aceptar o rechazar invitación a un torneo
Un usuario invitado a un torneo tendrá una notificación en su pantalla de notificaciones. La misma tendrá un botón para aceptar la invitación y otro para rechazarla. En caso de aceptarla, comenzará a participar del torneo. Una vez tomada la decisión, la notificación es eliminada.