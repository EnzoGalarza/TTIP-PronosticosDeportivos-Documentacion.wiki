# Diagrama de casos de uso:
![image](https://user-images.githubusercontent.com/42482452/197338494-341d0f51-eb08-4e97-ba1a-af238d54d498.png)

## Registrarse en la aplicación y loguearse
* El usuario puede seleccionar una foto de perfil al registrarse y la misma se visualiza al ingresar a la aplicación.

## Crear torneo
* El usuario puede crear un nuevo torneo. Para esto seleccionará un nombre, una competencia y los criterios de puntuación.
* Criterios de puntuación:
  - Ganador: El usuario suma puntos si acierta al ganador, o el empate en caso de producirse.
  - Acercamiento: El usuario suma puntos en caso de que ambos resultados pronosticados tengan una diferencia menor o igual a 2 del resultado del partido.
  - Resultado parcial: El usuario suma puntos en caso de acertar los goles de uno de los equipos.
  - Resultado completo: El usuario suma puntos en caso de acertar el resultado exacto del partido.

## Visualizar torneo
* El usuario podrá visualizar los torneos en los que se encuentra participando. Si es el creador del torneo, podrá invitar a otros usuarios a participar del mismo.
* Los usuarios participantes podrán visualizar al resto de sus competidores junto con sus respectivos puntajes.

# Diagrama de arquitectura:
![image](https://user-images.githubusercontent.com/42482452/197341229-cf17c9d9-6414-40d6-b0ef-4e673c9c6cf7.png)
