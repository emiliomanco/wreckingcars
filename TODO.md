# Wrecking Cars — estado y pendientes

The whole game lives in one file, `index.html`. It uses Three.js 0.165 from jsDelivr through an import map, with no build step.

## How to work on it
- **Physics.**
  - Rigid body at 120 Hz with raycast suspension and Pacejka-like tyres.
  - Crushing is energy-based: `crushDepth(E,F0)`.
  - The frame bends, panels swing on hinges, and cars can catch fire, leak fuel and explode.
  - Mechanical parts take damage: `car.cm = {eng,gbx,rad,str}`, plus temperature, oil, fuel, suspension, brakes and half-shafts. The K key shows the status panel.
- **Test hooks.** `window.__wc` exposes `player`, `cars`, `sim(sec)`, `openMenu`, `openHelp`, `cam(yaw,pitch,dist)`, `ignite`, `explode`, and for races `RACE`, `RW`, `TRACKS`, `startRace(cfg)`, `exitRace()`, `RaceAI`, `useItemR`, `NET`, `genTrack`, `show(screen)`, and for soccer `SOC`, `SocAI`, `ballStep`.
  - `sim(sec)` also runs the bots and the race logic, so a whole race can be simulated headless (~45 ms per simulated second with 8 cars).
  - Online can be tested without WebRTC by swapping PeerJS for a BroadcastChannel fake between two tabs; `?peer=host:port` points PeerJS at a local PeerServer.
  - `sim(sec)` runs the physics synchronously. Use it to test crashes, because a preview tab in the background throttles requestAnimationFrame.
  - The Help popup and the menu block input. Call `openMenu(false)` and `openHelp(false)`, and set `player.input.handbrake=0`.
  - A fresh car: `dispatchEvent(new KeyboardEvent('keydown',{code:'KeyR'}))`.
- **Local preview.** Serve the folder with a local server and replace the jsDelivr three URL with a local copy of `three@0.165.0` if there is no network.
- **Rules.**
  - Do not use subagents; the user asked for everything to be done directly.
  - Reply to the user in Spanish, briefly.
  - Original names, no copyrighted characters or art: the items are realistic adaptations.

## Hecho
- **Menú principal**: MUNDO LIBRE, CARRERA ONLINE (crear sala / unirse con código de 6 letras), PRÁCTICA CON BOTS, GARAJE, CONTROLES, AJUSTES (calidad, AO, sombras, volumen, FPS). Esc abre el menú de pausa en juego.
- **20 coches** con siluetas propias, incluidos superdeportivos (Furia GTR, Velocista 720 de motor central, Stellare V12 GT delantero), Voltio EV eléctrico 4x4, rally 4x4, limusina, camión, clásico, urbano, policía, taxi y buggy. Las tarjetas muestran MANUAL/AUTOMÁTICO, tipo, tracción, Nm y kg.
- **Garaje / preparación**: llantas (calle, lisas de carreras, derrape, todo terreno), motor (serie, etapa 1, etapa 2), suspensión (calle, deportiva, todo terreno) y tracción (de serie, trasera, delantera, 4x4). Afecta agarre por superficie, peso y par. `TIRES`, `ENGINES`, `SUSPS`, `DRIVES`, `tunedSpec()`.
- **Agarre**: base más alta (`BASE_MU`), se desliza menos en modo libre; llantas lisas/derrape para quien quiera derrapar.
- **Vuelcos**: los coches altos vuelcan en giros bruscos; cualquier coche que hace un trompo a mucha velocidad (más de ~40° de deriva) o que derrapa de lado sobre tierra/hierba puede dar vueltas de campana (fuerza de "mordida" del flanco/llanta).
- **Modo carrera**: 11 pistas (Desierto, Puerto, Paso Alpino, Costa Tropical, Neón Nocturno, Bosque Lodoso de tierra, Autódromo Central, Volcán Activo, Selva Esmeralda de tierra, Valle Otoñal, Glaciar Boreal de noche con aurora), vueltas de ~2 min, saltos, curbs, muros, vallas, escenario por tema, semáforo de salida, minimapa, nombres sobre los coches, checkpoints secretos cada 20 m con reaparición en coche nuevo idéntico (motor inhabilitado, volcado, atascado, fuera de pista o tecla R).
  - `genTrack` acepta `ks` (armónicos del trazado) y `amp` por pista: las 5 nuevas tienen curvas más cerradas (radio mínimo ~26–50 m) que las 6 originales.
  - `buildTrackside` viste todas las pistas: tribuna con público y edificio de boxes en la recta de salida, tribunas extra en las curvas más cerradas (4 en el Autódromo), carteles de chevrones y muros de neumáticos en el exterior de las curvas, 16 vallas publicitarias de marcas inventadas (`BRANDS`), 2 arcos publicitarios sobre la pista y farolas en las pistas de noche.
- **17 objetos** con probabilidad según la posición, con o sin poderes; misiles casi destruyen un coche, el blindaje pesado casi anula el daño. El misil guiado fija objetivo hasta 110 m y vive 32 s; el misil crucero al líder viaja a 230 m/s por la pista y cae en picado a 140 m/s.
- **Regla de transmisión** que elige el anfitrión: solo automáticos, solo manuales o ambos.
- **Online P2P** con PeerJS 1.5.4 (estrella, el anfitrión reenvía), ID del anfitrión `wcars-CODIGO`, estado a 20 Hz con predicción, eventos de objetos/impactos.
- **Bots**: control de tracción, contravolante, frenan antes de los saltos, esquivan y usan objetos; se reinician si no avanzan. Más rápidos: velocidad de curva calculada con 12.5 m/s² (9.5 en tierra) y habilidad 0.93–1.0.
- **Fútbol de coches** (`RACE.soc`, objeto `SOC`, sección `SOCCER` en index.html): Estadio Chatarra cerrado de 108×156 m (techo a 30 m) con techo, porterías con red, gradas y focos. Equipos AZUL/NARANJA 1v1–4v4 (bots rellenan; el color del equipo pinta el coche), 3/5/7/10 min, gol de oro si hay empate. Balón (`ballStep`) a 120 Hz con rebote, giro y choque contra coches (OBB). Chocar balón, paredes o suelo no hace daño (`car.noEnv`); los choques entre coches sí (energía ×0.45). Nitro 0–100 % (6 pods grandes de 100 %, 18 pequeños de 12 %). Controles: Espacio salta / doble salto / voltereta con dirección, Shift nitro, W/S y A/D giran en el aire, X+A/D rueda, P fija/suelta la cámara en el balón (V también). Sin R: si te destruyen el motor explotas y reapareces a los 3 s con 0 % de nitro. Grip ×1.3, estabilizador de balanceo con ruedas en el suelo (no vuelca) y límite de giro (sin trompos salvo con X). Choques entre coches: umbral 9 m/s y energía ×0.5 (a 50 km/h no pasa nada; hacen falta ~2 choques a 180 km/h). Giro en el aire más lento (3.3 rad/s). Con poderes: cajas en el campo, mismos 17 objetos adaptados (misiles empujan el balón, cohete carga el balón). Online: el anfitrión manda balón, marcador, reloj y saques; los invitados predicen el balón y envían sus toques. Bots `SocAI`: atacante/apoyo/portero por cercanía, saltan y dan volteretas al balón; frenan para encarar el balón (ya no lo rodean sin fin), se alinean antes de tirar y sus toques se desvían hacia la portería rival (hasta ~29° en campo rival, con más fuerza). El apoyo defiende más adelantado y el tercer bot espera en el medio campo (antes había dos porteros). Prueba con todos bots: 2v2 ~3–5 goles en 200 s, 3v3 ~4 en 150 s (antes 1). En cada saque todos los coches reaparecen reparados.
  - Paredes y techo conducibles: el estadio es una sola superficie suave (`socSD(x,y,z)`: caja redondeada con esquinas de radio `RC` vistas desde arriba y rampas curvas de radio `RF` entre suelo, paredes y techo; la rampa baja a `RFG` junto a las porterías). Ruedas (`socRay`, trazado de esfera), casco, balón y cámara usan esa distancia y su gradiente (`socN`). En `socCarCtl` las ruedas se pegan a la superficie y se cancela parte de la gravedad en paredes; si vas lento en pared o techo te despegas. Se puede saltar desde la pared. La cámara de fútbol gira con la superficie.
  - Pendiente: probar online con WebRTC real (en el contenedor solo se probó con el fake de BroadcastChannel).
- **Conducción general** (todos los modos): `ACCEL=1.4` (más par), más ángulo de dirección a velocidad, asistencia de agarre `GRIP_ASSIST` (sin freno de mano quita el deslizamiento lateral y limita el giro para no trompear; las llantas de derrape conservan más deslizamiento), `ROLL_RELIEF=0.62` y mordida de flanco/tierra solo con derrapes grandes y rápidos (ya no vuelcan al girar despacio). Llantas: calle 1.15, slick 1.34, derrape 0.95, todo terreno 1.30 asfalto / 1.50 tierra. La cámara se aleja con la velocidad. Arreglado: motores de pocas rpm (camión) no arrancaban a fondo (el embrague automático pasaba del corte).
- **Salida de carrera**: semáforo tipo F1 en pantalla (5 luces rojas cada 0.7 s y todas verdes a los 4.2 s, `START_T`) con pitidos; en la parrilla el embrague va pisado y las 4 ruedas bloqueadas (antes los de tracción delantera/4x4 se movían).
- En carrera las fugas de refrigerante/aceite y el desgaste por calor van a 30 % de la velocidad del modo libre (las carreras son cortas).

## Ideas pendientes
- Repetición / cámara de foto al terminar.
- Editor de pistas.
- Chat rápido en la sala.
- Fútbol: repetición del gol, más estadios.
- Afinar la IA en el pelotón (todavía chocan y reaparecen a veces).
