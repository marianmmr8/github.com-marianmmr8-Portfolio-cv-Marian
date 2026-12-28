# 🕛 El museo de medianoche

**Un escape room 3D cooperativo para 1 a 4 jugadores que se juega en el navegador, sin instalar nada y sin registrarse.**

👉 **[Jugar ahora](https://videojuego-escape-room.onrender.com)**

![La torre del mago, con sus cuatro fantasmas](escape-room-torre.jpg)

> ⏳ Está en un servidor gratuito que se duerme cuando nadie juega. Si la página tarda, espera más o menos un minuto.

## 🗝️ De qué trata

Os habéis quedado encerrados en un museo. A las doce de la noche las exposiciones despiertan, y para salir hay que cruzar las cuatro salas antes de que se acabe el tiempo de cada una.

Es un juego para hablar: **cada jugador ve pistas distintas**, así que hay que compartirlas para resolver las pruebas.

## 🎮 Cómo se juega

1. Entrad todos en la página y escribid **el mismo código de partida**.
2. Elegid visitante y dificultad. El modo fácil da 5 minutos más en cada sala.
3. Tocad la reliquia del vestíbulo para empezar.

| Acción | Ordenador | Móvil |
|---|---|---|
| Moverse | `W` `A` `S` `D` | Mando en pantalla |
| Mirar | Ratón o flechas | Arrastrar con el dedo |
| Usar un objeto | `E` | Botón de usar |
| Pausar | `P` | Botón de pausa |

También se puede jugar con mando de Xbox o PlayStation.

## 👥 Quiénes lo hemos hecho

Es un proyecto de clase en equipo. Cada persona se encargó de una sala:

| Sala | Quién |
|---|---|
| 🧙 **La torre del mago** | **Marian (marianmmr8)** |
| ⚱️ La tumba del faraón | Totilla |
| 🧪 El laboratorio | jacinto270 |
| ☢️ El búnker | iAmYisuS |

## 🧙 Mi parte: la torre del mago

Es la primera sala del museo. Un libro os lanza una maldición y tenéis 15 minutos (20 en fácil) para no convertiros en sapos. Tiene tres actos:

1. **El caldero loco.** Hay que resolver adivinanzas para preparar la poción correcta.
2. **El retrato mentiroso.** Un retrato hace preguntas y el equipo recibe cuatro pistas, pero una es mentira. Se responde entrando todos en el círculo correcto, con ayuda de un mapa mágico.
3. **El duelo final.** Hay que colocar bien los espejos en tres hechizos, con adivinanzas y pistas de lógica, para convertir al mago en sapo.

Lo que he añadido a mi sala:

- **Cuatro fantasmas** que recorren la torre: Don Puchero, Doña Violeta, Sir Pocacabeza y el gato Bigotes.
- **Una ventana con tus pistas** al acercarte a un espejo, para que no se pierdan al fallar. Cada jugador ve solo las suyas.
- **Dificultad según el equipo:** el juego pregunta cuántos sois y se adapta, de 1 a 4 jugadores.
- **Pistas limitadas:** se pueden comprar tres, y cada una cuesta más tiempo.
- **Adaptación al móvil** del mapa y de los menús de la sala.

También he **publicado esta versión en internet**.

## 🧩 Problemas que me encontré

- **Las pistas se perdían.** Salían una vez y, si fallabas, desaparecían. Por eso hice la ventana de pistas.
- **La última prueba no quedaba bien a la primera.** Era demasiado simple, luego demasiado enrevesada. La cambié varias veces hasta dejar frases claras que se resuelven pensando.
- **En el móvil, el mapa tapaba los botones.** Lo recoloqué y lo hice más pequeño en pantallas táctiles.
- **Trabajar varios a la vez.** Usamos una rama de Git por sala. Fui juntando a menudo los cambios del equipo con los míos y adaptando mi sala cuando cambiaba algo común, como el reloj.
- **Dónde publicarlo.** El plan gratuito de Vercel corta las conexiones largas, y este juego necesita un servidor siempre conectado con los jugadores. Por eso está en Render.

## 💻 Tecnologías

| Tecnología | Para qué se usa |
|---|---|
| **JavaScript** | Todo el juego, en el navegador y en el servidor |
| **Three.js** | Las salas y los personajes en 3D |
| **GSAP** | Animaciones |
| **Node.js y Express** | Servidor del juego |
| **Socket.IO** | Que todos los jugadores vean lo mismo a la vez |
| **Docker y Render** | Publicarlo en internet |

Las soluciones se comprueban siempre en el servidor y nunca se envían al navegador, para que no se puedan hacer trampas.

En mi parte he trabajado con ayuda de inteligencia artificial (Claude Code).
