# Gestor de Estrés – CIO Simulator

![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green.svg)
![Estado: Estable](https://img.shields.io/badge/Estado-Estable-brightgreen)
![Modo: Simulador](https://img.shields.io/badge/Modo-Simulador-critical)
![Tecnología: HTML/JS](https://img.shields.io/badge/Tecnolog%C3%ADa-HTML%2FJS-informational)
![Rol: Formación CIO](https://img.shields.io/badge/Rol-Formaci%C3%B3n%20CIO-blueviolet)

> **Objetivo:** que el alumnado, en el rol de **CIO**, aprenda a dimensionar infraestructura, ajustar políticas de seguridad y gestionar **estrés de carga** (tráfico, capacidad y latencia) en una arquitectura web simplificada, tomando decisiones técnicas con presupuesto limitado.

---

## Índice

1. [Descripción general del simulador (ES)](#1-descripción-general-del-simulador-es)  
2. [Cómo usar la mecánica en el aula (ES)](#2-cómo-usar-la-mecánica-en-el-aula-es)  
3. [Objetivos didácticos (ES)](#3-objetivos-didácticos-es)  
4. [Resolución sugerida / guía docente (ES)](#4-resolución-sugerida--guía-docente-es)  
5. [Exercise overview (EN)](#5-exercise-overview-en)  
6. [How to run the simulator in class (EN)](#6-how-to-run-the-simulator-in-class-en)  
7. [Learning goals (EN)](#7-learning-goals-en)  
8. [Suggested walkthrough for instructors (EN)](#8-suggested-walkthrough-for-instructors-en)  
9. [Licencia](#9-licencia)  
10. [Glosario de términos](#10-glosario-de-términos)  

---

## 1. Descripción general del simulador (ES)

### 1.1. Arquitectura técnica

- El fichero implementa una **aplicación web de una sola página (single page application, SPA)** construida en **HTML**, **CSS** y **JavaScript**.  
- El diagrama central de red se dibuja en un elemento **`canvas`** y las métricas se representan con un gráfico de líneas en tiempo real mediante **Chart.js**.  
- Un objeto de **estado de juego (game state)** almacena:
  - Número de caso (hasta 50 **niveles / levels**).  
  - Presupuesto disponible.  
  - Inventario elegido (un **firewall**, un **load balancer** y un **cluster** de servidores).  
  - Parámetros tácticos (rigidez de **WAF** y **elasticidad** de los servidores).  
  - Historial de simulación (tráfico, procesado, **latencia** y estrés por instante).  
- Un **bucle de animación** redibuja la topología, mientras un **temporizador de simulación** avanza la partida en pequeños pasos (**ticks**).

Además, se integra **jsPDF** para generar un informe en **PDF** cuando el profesorado activa un pequeño **cheat code** de teclado (secuencia `1-4-1-2`).

---

### 1.2. Interfaz de usuario y paneles

La interfaz está organizada en varias zonas principales:

1. **Barra superior (top bar)**  
   - Botón de reinicio de simulación.  
   - Título (“Gestor de Estrés – CIO Simulator”) y estado del caso (CASO *n* / 50).  
   - Acceso rápido al **glosario** integrado.  
   - Indicadores de **presupuesto** y estado del **cluster** (servidores activos/caídos).  
   - Botón para cambiar el tema visual (incluye **modo oscuro**).  

2. **Panel izquierdo – Tienda y políticas tácticas**  
   - **SEGURIDAD PERIMETRAL**  
     - Catálogo de opciones de **firewall** con distinto coste y rigidez.  
   - **DISTRIBUCIÓN DE CARGA**  
     - Diferentes tipos de **load balancer** con mayor o menor capacidad de amortiguación.  
   - **CLUSTERS DE PROCESO**  
     - Varias configuraciones de **servidor** (desde pequeño **VPS** hasta cluster potente).  
   - **POLÍTICAS TÁCTICAS**  
     - **Slider** de “Rigidez WAF”.  
     - **Slider** de “Elasticidad” (simula **auto-scaling / autoescalado** y cierto **overclocking** bajo picos).

3. **Zona central – Topología y gráfico en tiempo real**  
   - Topología simplificada:
     - Nodo “Internet”.  
     - Nodo **Firewall**.  
     - Nodo **Balancer**.  
     - Varios nodos de **servidor** que forman el **cluster**.  
   - Cada servidor cambia de color según su **estrés** y su salud.  
   - Debajo, un gráfico de **Chart.js** muestra:
     - Tráfico entrante (en **requests per second, req/s**).  
     - Tráfico procesado.  
     - **Latencia** media (en **milliseconds, ms**).

4. **Panel derecho – Consola de mando / dashboard**  
   - **INTELIGENCIA – CASO N**  
     - Descripción narrativa del escenario.  
     - **Consejo táctico** para orientar la configuración.  
     - Estimación de tráfico pico en **req/s**.  
   - **CAPACIDAD ESTIMADA VS DEMANDA**  
     - Medidor visual de capacidad vs demanda (verde / ámbar / rojo).  
   - **Cálculo de ESTRÉS**  
     - Fórmula simplificada que relaciona tráfico filtrado, amortiguación del **load balancer** y capacidad del **cluster**.  
   - **Logs del sistema**  
     - Área de **logs** con mensajes timestamped (acontecimientos clave: errores de configuración, caída de nodos, etc.).  
   - Botón **“EJECUTAR ESCENARIO”** para lanzar la simulación.

---

### 1.3. Modelo de simulación de carga y estrés

Al pulsar “EJECUTAR ESCENARIO”:

1. **Validación previa**  
   - El simulador comprueba que exista al menos:
     - Un **firewall**.  
     - Un **load balancer**.  
     - Un servidor en el **cluster**.  
   - Si falta algo, genera un mensaje de error en los **logs** y bloquea la simulación.

2. **Cálculo por ticks de simulación**  
   En cada **tick**:
   - Se calcula un **tráfico bruto** a partir del tráfico objetivo del caso:  
     - Se usan variaciones senoidales (picos y valles) y ruido aleatorio para simular picos de carga y microincidencias.  
   - Se aplica el filtro del **Web Application Firewall (WAF)**:  
     - Una parte del tráfico se descarta en función de la rigidez y del tipo de **firewall** elegido.  
   - El tráfico filtrado se reparte entre los servidores del **cluster**:  
     - Cada servidor tiene una capacidad base (en **req/s**).  
     - La **elasticidad** ajusta temporalmente esa capacidad.  
     - Se calcula el **estrés** como tráfico recibido / capacidad efectiva.  
   - A partir del estrés:
     - Si es moderado, se mantiene una **latencia** baja.  
     - Si es alto, la latencia aumenta de forma no lineal.  
     - El servidor puede ir perdiendo salud hasta “romperse”.

3. **Cierre de escenario y puntuación**  
   - Se agregan:
     - Tráfico total entrante.  
     - Tráfico realmente procesado.  
     - Paquetes perdidos (**drop**).  
     - Latencia media.  
   - Se asignan de 1 a 3 **estrellas** según el resultado.  
   - Se entrega un **bonus** de presupuesto en función de las estrellas.  
   - Si la puntuación es suficiente, se desbloquea el siguiente caso.

4. **Cheat code docente**  
   - La secuencia de teclado `1-4-1-2` simula 50 casos “perfectos” y genera un informe **PDF** con **snapshots** de la topología y los resultados, útil para docencia sin jugar todos los niveles.

---

## 2. Cómo usar la mecánica en el aula (ES)

1. **Presentación del rol de CIO**  
   - Explicar al grupo que actúan como **CIO**, responsables de mantener la web en funcionamiento bajo tráfico cambiante y posibles ataques.  

2. **Lectura del panel de inteligencia**  
   - En cada caso:
     - Leer la descripción narrativa.  
     - Revisar el tráfico estimado en **req/s**.  
     - Analizar el consejo táctico (por ejemplo, “evita gastar demasiado en firewall en este escenario de blog personal”).  

3. **Diseño de arquitectura (tienda)**  
   - Con el panel izquierdo:
     - Elegir un **firewall**.  
     - Elegir un **load balancer**.  
     - Componer un **cluster** con uno o varios servidores.  
   - Recordar que:
     - Cada compra consume presupuesto.  
     - Vender devuelve el coste, lo que permite experimentar.  

4. **Ajuste de políticas (sliders)**  
   - **Rigidez WAF**:  
     - Baja: más tráfico pasa, más riesgo, menos falsos positivos.  
     - Alta: más bloqueo, más seguridad, pero más falsos positivos y menor capacidad útil.  
   - **Elasticidad**:  
     - Baja: servidores estables pero menos flexibles.  
     - Alta: más capacidad en picos, pero riesgo de “quemar” los nodos bajo estrés prolongado.

5. **Uso del medidor de capacidad y fórmula de estrés**  
   - Pedir al alumnado que:
     - No ejecute el caso hasta que la barra de capacidad esté, al menos, en ámbar.  
     - Razone si la estimación de **estrés** es asumible.  

6. **Ejecución del escenario y observación**  
   - Al ejecutar:
     - Seguir el gráfico de **Chart.js** (tráfico, procesado, latencia).  
     - Observar cambios de color en los servidores.  
     - Leer los **logs** para entender qué está ocurriendo.

7. **Debriefing / análisis de resultados**  
   - Tras el informe final del caso:
     - Revisar estrellas, latencia media y paquetes perdidos.  
     - Preguntar:
       - ¿Se ha sobredimensionado la infraestructura (**over-provisioning**)?  
       - ¿Se ha quedado corta (**under-provisioning**)?  
       - ¿Ha sido adecuada la rigidez del **WAF**?  
       - ¿El **load balancer** era suficiente?

8. **Repetición en casos posteriores**  
   - Subir progresivamente la dificultad y fomentar que el alumnado justifique sus decisiones con argumentos técnicos y de negocio.

---

## 3. Objetivos didácticos (ES)

1. **Comprender el rol del CIO**: decisiones técnicas con impacto directo en negocio y servicio.  
2. **Practicar el dimensionamiento de capacidad** (relación entre **throughput**, **latencia**, tráfico y número/tipo de servidores).  
3. **Introducir la lógica de filtrado** (efectos del **firewall** y del **WAF** en seguridad y capacidad efectiva).  
4. **Explorar elasticidad y resiliencia** ante picos de carga.  
5. **Interpretar métricas y logs** para tomar decisiones informadas.  
6. **Reflexionar sobre trade-offs** coste / rendimiento / seguridad, evitando tanto el **over-provisioning** como el **under-provisioning**.

---

## 4. Resolución sugerida / guía docente (ES)

> No es una solución única, sino una referencia para orientar la discusión y la corrección.

### 4.1. Casos iniciales (1–5): tráfico bajo

- Escenarios tipo blog personal o pequeña web corporativa.  
- Propuesta:
  - Firewall intermedio.  
  - Load balancer básico.  
  - 1–2 servidores modestos.  
  - Rigidez WAF baja–media; elasticidad baja–media.  
- Debe observarse:
  - Latencia baja.  
  - Prácticamente sin paquetes perdidos.  

### 4.2. Casos medios (6–15): crecimiento y tráfico “viral”

- Escenarios tipo startup o servicio en expansión.  
- Propuesta:
  - Firewall un nivel por encima.  
  - Load balancer con mejor amortiguación.  
  - Más servidores o servidores más potentes.  
  - WAF en posición media; elasticidad media–alta.  
- Puntos de análisis:
  - Relación coste–beneficio de aumentar servidores vs mejorar balanceo.  
  - Impacto de subir demasiado la rigidez WAF (clientes legítimos bloqueados).

### 4.3. Casos altos (16–30): campañas tipo Black Friday

- Objetivo: trabajar con picos extremos de demanda.  
- Propuesta:
  - Cluster con varios servidores de alta capacidad.  
  - Load balancer de gama alta.  
  - Elasticidad alta pero vigilada.  
  - WAF suficientemente estricto para evitar ataques pero sin frenar ventas.  
- Discusión:
  - ¿Cuánto riesgo se asume para no perder negocio?  
  - ¿Cuál es el punto de equilibrio entre seguridad y rendimiento?

### 4.4. Casos avanzados (31–45): ciberataques dirigidos

- Escenarios donde hay indicios de **DDoS** o campañas maliciosas persistentes cercanas a una **APT**.  
- Propuesta:
  - Firewall de máxima calidad.  
  - WAF con rigidez alta.  
  - Load balancer con gran capacidad de absorción.  
  - Cluster robusto, evitando confiar solo en “más servidores”.  
- Actividad:
  - Comparar configuraciones “muchos servidores, poca seguridad” vs “infra más pequeña, seguridad muy estricta”.

### 4.5. Casos críticos (46–50): servicios esenciales

- Escenarios tipo sanidad, emergencias o infraestructuras críticas.  
- Propuesta:
  - Cluster amplio y redundante.  
  - Firewall y WAF en configuraciones altas, ajustando falsos positivos.  
  - Load balancer al máximo nivel disponible.  
- Cierre:
  - Conectar con continuidad de negocio y **ciberresiliencia** más allá de la pura disponibilidad técnica.

---

## 5. Exercise overview (EN)

The **CIO Simulator – Stress Manager** is a **single page application (SPA)** built with **HTML**, **CSS** and **JavaScript**. It simulates a simplified web architecture where students act as a **CIO** and decide:

- Which **firewall** to deploy.  
- Which **load balancer** to choose.  
- How many and which type of **servers** will form the **cluster**.  
- How strict the **WAF** policy will be.  
- How much **elasticity** to allow via **auto-scaling**.

The simulator generates synthetic traffic and shows in real time:

- Incoming traffic (in **requests per second, req/s**).  
- Processed traffic.  
- Average **latency** (in **ms**).  
- Server **stress** and health (through colours in the topology diagram).

After each **level**, a short report awards 1–3 stars and extra budget.  
A hidden **cheat code** (`1-4-1-2`) produces a full **PDF** report of “perfect” completion of 50 levels using **jsPDF**.

---

## 6. How to run the simulator in class (EN)

1. **Introduce the CIO role** and explain that students are responsible for keeping services online under variable load and potential attacks.  
2. For each **level**, ask students to read the **intelligence panel** and note the estimated peak traffic.  
3. In the left panel, they must:
   - Buy one **firewall**.  
   - Buy one **load balancer**.  
   - Build a **cluster** with one or more **servers**.  
   - Tune **WAF** rigidity and **elasticity** using the **sliders**.  
4. Before running the **simulation**, students should:
   - Check the capacity vs demand meter.  
   - Check the estimated **stress**.  
5. Run the scenario and observe:
   - The **Chart.js** graph (traffic, processed, **latency**).  
   - The colours of the servers.  
   - The system **logs**.  
6. Use the final stars, dropped traffic and average latency as a basis for a **post-incident review** and discussion on **trade-offs** between cost, performance and security.

---

## 7. Learning goals (EN)

- Understand the **CIO** perspective on infrastructure and security decisions.  
- Relate **throughput**, **latency**, traffic and server **stress**.  
- See how **firewall** and **WAF** settings influence both security and usable capacity.  
- Explore **elasticity** and **auto-scaling** as mechanisms for **cyber-resilience**.  
- Practise reading **logs** and performance graphs in a realistic **dashboard**.

---

## 8. Suggested walkthrough for instructors (EN)

- Use early levels to emphasise basic sizing and the impact of a simple **load balancer**.  
- Use mid levels for traffic spikes, **elasticity** and the risk of **over-provisioning** or **under-provisioning**.  
- Use “**Black Friday**” style cases to discuss business-focused **trade-offs**.  
- Use advanced scenarios to introduce **DDoS** and **APT** concepts informally.  
- Use the final critical levels to connect technical design with real-world critical services (healthcare, emergency systems, etc.).

---

## 9. Licencia

Este material (código del simulador y este documento) se publica bajo **licencia MIT**, que permite:

- Usar el software con cualquier propósito.  
- Copiarlo y redistribuirlo.  
- Modificarlo y crear obras derivadas.  

Siempre que se mantenga el aviso de copyright y el texto de la licencia.

```text
MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files...
```
---

## 10\. Glosario de términos

> Definiciones en castellano de todos los términos técnicos o en inglés utilizados en el documento.

-   **Badge**: pequeña imagen (generalmente de shields.io) que muestra información resumida (por ejemplo, licencia o estado) en la cabecera de un README.
    
-   **Licencia MIT (MIT License)**: licencia de software permisiva que permite usar, copiar, modificar y redistribuir el código, siempre que se conserve el aviso de copyright y la licencia.
    
-   **HTML (HyperText Markup Language)**: lenguaje de marcas utilizado para definir la estructura de una página web (títulos, párrafos, botones, formularios).
    
-   **CSS (Cascading Style Sheets)**: lenguaje de hojas de estilo que especifica la apariencia visual de una página web (colores, tamaños, disposición).
    
-   **JavaScript (JS)**: lenguaje de programación que se ejecuta principalmente en el navegador y permite dotar de lógica, interacción y animaciones a las páginas web.
    
-   **Aplicación web de una sola página / single page application (SPA)**: tipo de aplicación web que se carga una vez y actualiza su contenido de forma dinámica, sin recargar la página completa en cada acción.
    
-   **Canvas**: elemento de HTML que actúa como un lienzo gráfico donde se puede dibujar y animar mediante JavaScript.
    
-   **Top bar**: barra superior de la interfaz que agrupa título, controles y algunos indicadores globales.
    
-   **Glosario**: listado de términos con sus definiciones, normalmente al final de un documento.
    
-   **Modo oscuro (dark mode)**: esquema de colores de una interfaz donde el fondo es oscuro y los textos son claros, para reducir brillo y fatiga visual.
    
-   **CIO (Chief Information Officer)**: directivo responsable de la estrategia y gestión de los sistemas de información y tecnología de una organización.
    
-   **Simulador**: programa que reproduce de forma aproximada el comportamiento de un sistema real para ensayar decisiones o entrenar personas.
    
-   **Game state / estado de juego**: conjunto de variables que describen la situación actual de una partida (nivel, presupuesto, configuración elegida, etc.).
    
-   **Nivel / level / caso**: escenario concreto dentro del simulador, con unas condiciones de tráfico y riesgo definidas.
    
-   **Presupuesto**: cantidad de dinero virtual disponible para “comprar” elementos de infraestructura y seguridad en el simulador.
    
-   **Firewall**: dispositivo o programa que filtra el tráfico de red según reglas de seguridad, bloqueando conexiones no autorizadas o potencialmente maliciosas.
    
-   **Web Application Firewall (WAF)**: tipo de firewall especializado en tráfico de aplicaciones web, capaz de analizar peticiones HTTP y bloquear ataques a nivel de aplicación.
    
-   **Load balancer / balanceador de carga**: componente que reparte las peticiones entrantes entre varios servidores para evitar que uno solo se sature.
    
-   **Cluster**: conjunto coordinado de servidores que trabaja como un único sistema para aumentar capacidad, rendimiento o disponibilidad.
    
-   **Servidor / server**: equipo (físico o virtual) que presta servicios a otros dispositivos o usuarios, como páginas web, APIs o bases de datos.
    
-   **VPS (Virtual Private Server)**: servidor virtual proporcionado por un proveedor, que comparte hardware físico pero ofrece al usuario un entorno de servidor aislado.
    
-   **Elasticidad (elasticity)**: capacidad de una infraestructura para aumentar o disminuir sus recursos (por ejemplo, potencia o número de servidores) en función de la carga.
    
-   **Auto-scaling / autoescalado**: mecanismo automatizado que amplía o reduce recursos de cómputo (servidores, instancias) cuando la carga aumenta o disminuye.
    
-   **Overclocking**: práctica de hacer funcionar un componente de hardware por encima de sus parámetros nominales para ganar rendimiento, incrementando el calor y el riesgo de fallo.
    
-   **Latencia (latency)**: tiempo que tarda una petición en obtener respuesta; se suele medir en milisegundos.
    
-   **Milliseconds (ms)**: milésimas de segundo; unidad habitual para medir la latencia.
    
-   **Requests per second (req/s)**: número de peticiones que un sistema recibe o procesa cada segundo; mide carga y capacidad.
    
-   **Throughput**: caudal efectivo; cantidad de trabajo (por ejemplo, peticiones) que un sistema procesa por unidad de tiempo.
    
-   **Tráfico**: conjunto de peticiones o datos que circulan por la red hacia la infraestructura.
    
-   **Pico de carga**: momento en el que el tráfico alcanza valores muy superiores a los normales.
    
-   **Estrés (stress)**: en el simulador, relación entre el tráfico que recibe un servidor y la capacidad que tiene para procesarlo; a mayor estrés, mayor riesgo de fallo y latencia.
    
-   **Drop / paquetes perdidos**: tráfico que no puede ser procesado por falta de capacidad y se descarta.
    
-   **Bonus**: recompensa adicional (normalmente en forma de presupuesto extra) otorgada al conseguir buenos resultados en un nivel.
    
-   **Estrellas**: puntuación visual (por ejemplo, de 1 a 3) que resume la calidad del resultado en un escenario.
    
-   **Panel de inteligencia / intelligence panel**: área de la interfaz donde se muestra una descripción textual del escenario, la amenaza y el tráfico previsto.
    
-   **Consejo táctico**: recomendación breve sobre cómo configurar la arquitectura para ese escenario.
    
-   **Logs / registro de logs**: listado cronológico de mensajes generados por el sistema, que ayuda a entender qué ocurre (errores, avisos, cambios de estado).
    
-   **Timestamped**: con marca de tiempo; cada entrada de log va acompañada del momento exacto en que se produjo.
    
-   **Dashboard / consola de mando**: vista integrada con varios indicadores, gráficos y controles que permite monitorizar y gestionar un sistema de un vistazo.
    
-   **Widget**: componente gráfico autónomo dentro de una interfaz, como un medidor, un gráfico o una tarjeta de información.
    
-   **Slider**: control gráfico que permite ajustar un valor moviendo un cursor sobre una barra (por ejemplo, de 0 a 100).
    
-   **Bucle de animación (animation loop)**: secuencia repetitiva que se ejecuta muchas veces por segundo para actualizar y redibujar la pantalla en aplicaciones interactivas.
    
-   **Tick de simulación (simulation tick)**: paso discreto de tiempo dentro del modelo; en cada tick se recalculan las variables de la simulación.
    
-   **Chart.js**: librería JavaScript para crear gráficos interactivos (líneas, barras, etc.) en un elemento canvas.
    
-   **jsPDF**: librería JavaScript que permite generar archivos PDF directamente desde una aplicación web en el navegador.
    
-   **PDF (Portable Document Format)**: formato de documento pensado para ser visualizado igual en distintos dispositivos y sistemas operativos.
    
-   **Snapshot**: captura de estado en un momento concreto, normalmente en forma de imagen de la pantalla o de un canvas.
    
-   **Cheat code**: secuencia oculta (generalmente de teclas) que activa funciones especiales, atajos o ventajas dentro de un juego o simulador.
    
-   **Over-provisioning**: situación en la que se asignan más recursos de los necesarios (por ejemplo, demasiados servidores), aumentando costes sin un beneficio proporcional.
    
-   **Under-provisioning**: situación en la que se asignan menos recursos de los necesarios, provocando cuellos de botella, latencias altas y pérdida de tráfico.
    
-   **Trade-off**: compromiso; situación en la que mejorar un aspecto (por ejemplo, seguridad) implica empeorar otro (por ejemplo, rendimiento o coste).
    
-   **Ciberresiliencia / cyber-resilience**: capacidad de una organización o sistema para resistir y recuperarse de incidentes de ciberseguridad, manteniendo sus funciones esenciales.
    
-   **Post-incident review / post-mortem**: análisis formal que se realiza después de un incidente para entender qué pasó, qué falló y qué se puede mejorar.
    
-   **Black Friday**: evento comercial con grandes descuentos y picos extraordinarios de tráfico en tiendas online, usado como ejemplo de situación de carga extrema.
    
-   **DDoS (Distributed Denial of Service)**: ataque en el que muchos equipos distribuidos envían grandes volúmenes de tráfico para saturar un servicio y dejarlo inaccesible.
    
-   **APT (Advanced Persistent Threat)**: amenaza avanzada y persistente; grupo organizado con recursos que mantiene presencia prolongada en una red para lograr objetivos estratégicos.
