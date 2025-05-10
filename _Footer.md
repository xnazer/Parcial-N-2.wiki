El Servidor (Servidor.exe): Es el cerebro central del juego. Su principal función es:

Gestionar la partida: Controla las reglas del juego, el mazo de cartas, las manos de los jugadores, las batallas, las bóvedas y el progreso de las rondas.
Centralizar la lógica: Todas las decisiones cruciales del juego (quién gana una ronda, cómo se reparten las cartas, cuándo termina la partida) se toman en el servidor.
Comunicarse con los clientes: Escucha nuevas conexiones de jugadores, envía actualizaciones del estado del juego y recibe las acciones que los jugadores desean realizar (como la carta que eligen lanzar).

Los Clientes (Cliente.exe): Representan a cada uno de los jugadores. Su función es:

Enviar acciones: Reciben la entrada del jugador (por ejemplo, la carta que elige lanzar) y la transmiten al servidor para que la procese.


Configuración Inicial de la Partida:

Inicio del Servidor: Un usuario (o el "anfitrión") inicia el programa Servidor.exe. El servidor se activa y comienza a "escuchar" en un puerto específico (por ejemplo, el puerto 8080) en la red. 
El servidor pedirá el número de jugadores esperados para la partida (entre 2 y 4).

Conexión de Clientes: Cada jugador individual inicia el programa Cliente.exe. A cada cliente se le pedirá que ingrese la dirección IP del servidor al que desea conectarse. Una vez conectado, el servidor le asignará un ID de jugador único (ej. Jugador 1, Jugador 2, etc.).
Preparación del Juego: Una vez que todos los clientes esperados se han conectado, el servidor inicializa el juego, reparte las cartas iniciales a cada jugador y envía un primer "estado del juego" a todos los clientes para que sepan que la partida ha comenzado.


PARA JUGAR:
Se requiere tener la carpeta del proyecto. Para acceder a la dirección de dicha carpeta(pegarla en la terminal o git bash), se debe usar Git Bash o la terminal.
El encargado del servidor y cada jugador deben tener :
Para iniciar el servidor:

En Git Bash: ./Servidor.exe
En la Terminal: .\Servidor.exe
ejemplo: $ cd "/c/Users/jose/Desktop/Parcial-N-2"
$ ./Servidor.exe
y en la terminal: C:\Users\jose\Desktop\Parcial-N-2>.\Servidor.exe
en pantalla aparece algo similar a: 
Servidor escuchando en puerto 8080
Ingrese el numero de jugadores (2-4): 2
Esperando jugador 1...

Para unirse como jugador:

En Git Bash: ./Cliente.exe
En la Terminal: .\Cliente.exe
ejemplo: $ cd "/c/Users/jugador1/Desktop/Parcial-N-2" # Se asume que el proyecto está en el escritorio del jugador 1
$ ./Cliente.exe
y en la terminal:C:\Users\jugador1\Desktop\Parcial-N-2>.\Cliente.exe
en pantalla aparece algo similar a:
Conectado al servidor
IP del servidor: 192.168.1.100  # Aquí el jugador debe escribir la IP del servidor
Tu ID de jugador: 1

Al iniciar el servidor, y cuando los jugadores intenten conectarse, se les solicitará la dirección IP del servidor para poder ingresar.