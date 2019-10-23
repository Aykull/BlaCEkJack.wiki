## Funciones implementadas para la lógica de la tarea
### (bCEj X)

Función principal, recibe el número de jugadores y llama la función auxiliar. Se permite un máximo de tres jugadores y el crupier.

### (aux1bCEj X deck)

Recibe el número de jugadores y el deck, así construye la lista de jugadores con sus respectivas cartas y se mantiene el deck. Llama otra función auxiliar.

### (aux2bCEj X R1 R2 lenDeck deck) 

Esta función recibe la cantidad de jugadores, dos funciones aleatorias para conseguir las dos cartas iniciales de cada jugador, la longitud del deck y el deck mismo. Compara si las cartas son iguales antes de asignarlas, y seguidamente devuelve la lista con listas para las cartas de cada jugador y el dec.

### (modificarDeck pos pos2 cont cont2 deck)

Esta función es propimente para eliminar del deck dos cartas que ya han sido asignadas a los jugadores y que estas no se repitan a la hora de pedir carta. Recibe la posición de ambas cartas con dos contadores respectivamente y el deck. Su salida es el deck sin las cartas que han sido repartidas.

### (modificarDeck2 pos cont deck)

Esta función, trabaja similar a la anterior sin embargo solo elimina una carta del deck.

### (cartasAleatorias deck numRandom contRandom)

Sus entradas son el deck, un numero aleatorio y un contador aleatorio. Con esto su salida es asignar una carta aleatoria al jugador.


### (PedirCarta Jugador numRandom deck)

Para esta función se debe poner a que jugador, se calcula un número aleatorio y se pasa el deck. Con esto se busca asignar una carta al jugador que este en turno, y esta sería la salida de la función.

## Funciones implementadas para la interfaz de la tarea

### table

### deck

###