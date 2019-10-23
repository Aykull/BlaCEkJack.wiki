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

### (lenList lista)

Recibe una lista y su salida es la longitud de la misma.

### (recorrerDeck deck)

Función para iniciar el recorrido de una lista, su salida es una función auxiliar.

### (auxRecorrerDeck jugador randomC deck) 

Sus entradas son el jugador, una carta aleatoria del deck y el deck, en esta función se despliega un input para realizar pruebas, y en caso de cumplirse se pide una carta con la función (PedirCarta Jugador numRandom deck)

### (soliCarta j)

Es el input utilizado en (auxRecorrerDeck jugador randomC deck) para realizar las pruebas, su salida indica cual jugador esta solicitando carta y da la respuesta. 

### (PedirCarta Jugador numRandom deck)

Para esta función se debe poner a que jugador, se calcula un número aleatorio y se pasa el deck. Con esto se busca asignar una carta al jugador que este en turno, y esta sería la salida de la función.

### (aux1PedirCarta Jugador numRandom deck)

Sus entradas cuentan al jugador, un numero aleatorio y el deck. Sus conciciones son sobre cual jugador es, estando en uno se llaman dos funciones, (aux2PedirCarta Jugador numRandom deck) y (verificar21 listaJugador J).

### (aux2PedirCarta Jugador numRandom deck)

Se tiene en cuenta a cuál jugador se le agregará una carta aleatoria, así mismo se usa (verificar21 listaJugador J) y (cartasAleatorias deck numRandom contRandom) para saber si se puede agregar una carta y en caso de que sea posible, agregar una carta aleatoria a la lista de carta del jugador.

### (comparacion carta)

Se tiene una entrada de una carta y su salida es (auxComparacion carta cont deck), donde su contador inicia en cero.

### (auxComparacion carta cont deck)

Se inicia con las entradas, siendo estas la carta, el contador y el deck, en donde la función revisa que la carta solicitada este en el deck generado en la interfaz.

### (define (deckGUI carta deck)

Esta función recibe la carta que se desea graficar y el deck. En caso de que la carta sea cero, se da la primera carta del deck, en caso contrario se hace recursión en donde el número de la carta disminuye en una unidad y al deck se le quita la primera carta.

### (verificar21 listaJugador J)

## Funciones implementadas para la interfaz de la tarea

### table

### deck

###