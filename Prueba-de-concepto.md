###  Objetivo acordado con el docente:
Precargar partidos a apostar (creando el bootstrap/seeder o bien vía API si consiguen algo). Mostrar información de los partidos con un usuario hardcodeado (sin login), validar que se carguen antes del horario de comienzo del partido (o quince minutos antes). Guardar y que esa información luego se visualice la segunda vez que entrás. BONUS: que muestre logo de la camiseta o escudo del equipo.

### Diagrama de casos de uso:
![image](https://user-images.githubusercontent.com/42482452/190839466-88d24573-8ddb-4183-a86c-fc2740790155.png)


### Backend
Las clases principales del modelo son:
* Competition
* Match
* Team
* Pronostic

Las mismas se usan para almacenar la información recuperada con la API y mostrar algunas de sus características. Las competiciones contienen un emblema y un nombre, además de una lista con la totalidad de los partidos que se disputan en la misma. Un partido contiene un id y la información de los equipos involucrados, tanto local como visitante. Un equipo contiene una identificación, su escudo y su nombre. Un pronóstico contiene un id de partido y el resultado que ingresó el usuario para ese partido.

La comunicación con el frontend se hace a través de las siguientes clases:
PronosticController
MatchesController
CompetitionsControllers

### Frontend
Los componentes principales del frontend son:
* Home.js Aquí se muestran las competencias disponibles para visualizar sus partidos y poder pronosticar los resultados de los que todavía no empezaron.
* Matches.js Una vez elegida una competencia, en este componente se visualizan los partidos de la misma. Aquí el usuario puede ver los resultados de los partidos que ya finalizaron junto con el pronóstico y ademas, pronosticar los resultados de los partidos que están por jugarse.

### Caso de uso
* El usuario ingresa en la aplicación y ve la lista de competencias disponibles con los partidos a pronosticar. Luego selecciona una competencia y encuentra el listado de los partidos de la misma.
* En la página de los partidos, el usuario elige un resultado para un partido que aún no comenzó y lo guarda. Cuando vuelve a ingresar ve su pronóstico guardado para ese partido aún editable si el partido no comenzó.
* En la página de los partidos, el usuario edita un pronóstico guardado previamente y lo vuelve a guardar. Cuando vuelve a ingresar, ve su pronóstico actualizado para el partido correspondiente.


 
 

