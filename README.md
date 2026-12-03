# BarquitosBoomBoom-Deluxe
Cinco gatos, un océano entero por cruzar y cañones que no perdonan. Nacido en Python, Barquitos Boom Boom mezcla estrategia naval por turnos con habilidades de tripulación, trampas y maniobras sucias para arruinarle el plan al rival. Calcula cada tiro, arriesga el pellejo y manda a dormir a los barcos enemigos antes de que te manden al fondo.

🐱⚓ Barquitos Boom Boom 💥🚢
Donde la tripulación felina se encuentra con la guerra naval.

Barquitos Boom Boom es un juego de estrategia naval por turnos (¡sí, el clásico "Batalla Naval" pero con gatos!) desarrollado en HTML5/Canvas puro, en un solo archivo y sin instalar nada. Concebido y estructurado con el apoyo del modelo de IA Claude, mezcla la tensión de adivinar dónde se esconde la flota enemiga con habilidades especiales, pasivas de barco y una tripulación de michis que no tiene ningún respeto por el mar.

🚀 ¡Juega Ahora Mismo!

¡No necesitas instalar nada para empezar a hundir barcos! Puedes jugar a Barquitos Boom Boom directamente desde tu navegador a través de GitHub Pages:

👉 https://loepoldoo.github.io/Barquitos-Boom-Boom/ 👈

📸 Vista Previa y Concepto
En Barquitos Boom Boom, colocas tu flota en un tablero de 10×10 y cada barco lleva a bordo a un gato con un oficio y una habilidad única. Dispara, usa sonar, repara con trampas, esquiva, sabotea y hunde todos los barcos enemigos antes de que ellos hundan los tuyos. Juega contra la computadora, pasa el dispositivo con un amigo o... ¡desafía a alguien en línea desde otro celular!

⚡ Características Principales
5 Gatos con Oficio, 5 Estilos de Juego:
🐱 Capitán (Gato Gordo): Esquiva — el siguiente disparo contra el barco elegido puede fallar (50%). Fuego — baja 1 turno el enfriamiento de tus demás barcos.
🍊 Artillero (Gato Naranja): Salva — dispara a un cuadro de 2×2. Perforante — si aciertas, también disparas a la casilla siguiente, en la dirección que elijas.
🔧 Ingeniero (Gato Siamés): Reparar + Trampa — arregla una pieza dañada y déjale una trampa: si el enemigo la golpea, se revelan 2 casillas de sus barcos.
📡 Radarista (Gato Calvo): Sonar — te dice si hay barcos en una zona de 3×3, pero no dónde están. ¡Hay que deducir!
😼 Saboteador (Gato Negro): Desvío — el próximo disparo enemigo se desvía a una casilla vecina. Bloqueo — el rival no puede usar habilidades en su siguiente turno.
6 Tipos de Barco con Pasiva Propia: 
🛫 Portaaviones (5 casillas): Blindaje — 15% de absorber cada impacto.
🛡️ Acorazado (4): Furia de acero — al recibir daño sin hundirse, su gato recarga 1 turno.
⚡ Destructor (3): Radio blindada — su gato ignora el Bloqueo.
🤫 Submarino (3): Casco silencioso — inmune al Sonar enemigo.
🔌 Buque Electrónico (3): Sobrecarga — su gato recarga 1 turno antes.
🎭 Señuelo (2): Humo de señuelo — tu Esquiva sube de 50% a 65% mientras siga a flote.
Tres Formas de Jugar:
🤖 Contra la computadora: con 3 dificultades (Fácil, Normal y Experto) donde la IA persigue impactos, usa sonar y cambia de táctica.
🎮 Jugador local: dos personas, un solo dispositivo, ¡con pantalla de relevo para que nadie espíe!
🌐 En línea: 1 contra 1 desde dos dispositivos distintos con un código de sala de 4 letras (o un enlace para invitar).
Flota Ajustable: elige jugar con 3, 4 o 5 barcos por jugador.
Guardado Automático: ¿Se acabó el recreo? Continúa tu partida contra la computadora donde la dejaste.
Audio Felino: efectos de sonido y música, con maullidos incluidos, generados en tiempo real con la Web Audio API.
Animaciones con Alma: explosiones, humo, burbujas de escudo, sonar, chispas de reparación y una tripulación que reacciona a cada disparo.
Funciona en PC y celular: controles táctiles o de mouse, y pantalla completa con un toque.

🕹️ Controles del Juego
Acción	Tecla / Control
Disparar	Clic / toque sobre el tablero enemigo
Usar habilidad de un gato	Tocar su tarjeta, o teclas 2 a 9 (según el barco)
Volver al disparo normal	1 o Esc
Elegir opción de habilidad	Q / W / E
Dirección del disparo Perforante	Flechas de dirección
Colocar flota: rotar barco	R
Colocar flota: elegir tipo de barco	1 a 6
Colocar flota: cancelar selección	Esc
Pantalla Completa	Botón ⛶ de la esquina

🌐 Cómo Jugar en Línea
1. Uno elige 🌐 Jugar en línea → Crear sala y recibe un código de 4 letras.
2. Le pasa el código (o el botón "Copiar enlace para invitar") a su rival.
3. El rival elige Unirme a una sala, escribe el código y pulsa Conectar.
4. Los dos colocan su flota (la cantidad de barcos la define quien creó la sala) y ¡a disparar por turnos!
5. Al terminar pueden pedir la revancha sin volver a crear la sala.

Notas importantes:
La conexión es directa entre navegadores (WebRTC con PeerJS), sin servidor de juego propio.
Ambos jugadores deben usar la misma versión del juego.
Si alguien se desconecta o bloquea el celular, la partida termina.
En algunas redes muy cerradas (wifi de oficinas o escuelas, ciertos datos móviles) puede no conectar. Si pasa, prueben con otra red.
Pensado para jugar entre amigos y familia: ambos navegadores conocen las dos flotas para correr las mismas reglas, así que no es un entorno a prueba de trampas.

🛠️ Requisitos e Instalación
No requiere instalación: es un juego autónomo en un solo archivo HTML5/JS Canvas.

Ejecutar la versión Web (HTML)
Descarga el archivo index.html.
Ábrelo en cualquier navegador moderno (Chrome, Firefox, Edge, Safari).
¡Empieza a jugar directamente! (El modo en línea necesita conexión a internet y que el juego esté alojado en una dirección web, como GitHub Pages.)

Publicarlo en tu propio GitHub Pages
Clona este repositorio o descarga los archivos:
git clone https://github.com/loepoldoo/Barquitos-Boom-Boom.git
cd Barquitos-Boom-Boom
Sube tus cambios a GitHub.
En el repositorio ve a Settings → Pages y selecciona la rama main (carpeta root).
En unos minutos tu juego estará disponible en https://tu-usuario.github.io/Barquitos-Boom-Boom/

📂 Estructura del Proyecto
Barquitos-Boom-Boom/
├── index.html    # Juego completo para navegador (Canvas + JS + Audio Synthesizer + Multijugador PeerJS)
└── README.md     # Documentación oficial

🤖 Créditos y Co-Creación
Concepto y Diseño Original: Creado por amantes de los gatos y de la estrategia naval (Leonardo Peltz Macias).
Desarrollo y Asistencia de IA: Co-diseñado con la Mano de Claude, optimizando la arquitectura del juego por turnos, la IA de la computadora, las habilidades y pasivas de cada barco, el audio en tiempo real con la Web Audio API y el modo multijugador en línea.
Conexión en línea: PeerJS (WebRTC).

📜 Licencia
Este proyecto está bajo la Licencia MIT. ¡Siéntete libre de modificarlo, mejorarlo y añadir más michis al mar!
