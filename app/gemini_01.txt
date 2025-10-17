Aquí tienes un análisis y explicación del funcionamiento del código fuente proporcionado, junto con la evolución de las variables solicitadas.

## Análisis General del Funcionamiento del Código

El código describe una aplicación *bare-metal* (sin sistema operativo) para un microcontrolador STM32. El objetivo es implementar un sistema interactivo simple con un menú, controlado por botones y mostrado en una pantalla LCD.

La arquitectura es un **sistema cooperativo basado en eventos y tiempo** (mencionado en los comentarios como "Event-Triggered Systems (ETS)"). No utiliza un sistema operativo en tiempo real (RTOS), sino un bucle principal (o "super-loop") que gestiona la ejecución de diferentes módulos ("tareas").

El flujo general es el siguiente:

1.  **`main.c`**: Es el punto de entrada. Inicializa el hardware del STM32 (reloj, GPIOs, UART) usando la biblioteca HAL de ST. Llama a `app_init()` una vez para configurar la aplicación.
2.  **Bucle Infinito**: `main.c` entra en un `while(1)` que llama repetidamente a `app_update()`.
3.  **`stm32f1xx_it.c`**: Maneja las interrupciones. La más importante es `SysTick_Handler`, que se ejecuta a intervalos regulares (generalmente 1ms).
4.  **`app.c` (Callback de SysTick)**: `SysTick_Handler` llama a `HAL_SYSTICK_Callback` (definida en `app.c`). Esta función es el "latido" (heartbeat) del sistema e incrementa tres contadores de ticks: `g_app_tick_cnt`, `g_task_sensor_tick_cnt` y `g_task_menu_tick_cnt`.
5.  **`app.c` (Scheduler)**: `app_update()` actúa como un planificador (scheduler) simple. Comprueba si `g_app_tick_cnt` es mayor que cero. Si lo es, significa que ha pasado un tick.
6.  **Ejecución de Tareas**: Cuando `app_update` detecta un tick, ejecuta secuencialmente las funciones `_update` de todas las tareas registradas (en este caso, `task_sensor_update` y `task_menu_update`).
7.  **Medición de Tiempo**: `app_update` mide el tiempo de ejecución (en microsegundos) de cada tarea usando un contador de ciclos (`cycle_counter`).

---

## Análisis por Archivo

* **`main.c`**: Configura el hardware básico (reloj, GPIO, UART) e inicia la aplicación llamando a `app_init()` y luego ejecuta `app_update()` en un bucle infinito.
* **`app.c`**: Es el núcleo de la aplicación.
    * Define una lista de tareas (`task_cfg_list`) que incluye `task_sensor` y `task_menu`.
    * `app_init()`: Inicializa el logger, el contador de ciclos y llama a las funciones `_init` de cada tarea. También inicializa los contadores de ticks globales.
    * `app_update()`: Es el planificador. Se activa por `g_app_tick_cnt`. Mide el tiempo de ejecución de cada tarea y actualiza el `WCET` (Worst-Case Execution Time) y el `g_app_runtime_us` (tiempo total de ejecución del ciclo).
    * `HAL_SYSTICK_Callback()`: Es la ISR (Interrupt Service Routine) del SysTick. Incrementa los contadores de ticks de la app y de cada tarea.
* **`task_sensor.c`**: Gestiona la lógica de los botones (ENT, NEX, ESC).
    * Implementa una **máquina de estados de antirrebote (debounce)** para cada botón (estados: UP, FALLING, DOWN, RISING).
    * `task_sensor_update()` se ejecuta en cada tick de la app, pero solo procesa su lógica si su propio contador (`g_task_sensor_tick_cnt`) es positivo.
    * Cuando se detecta una pulsación de botón válida (después del antirrebote), llama a `put_event_task_menu()` para enviar un evento a la tarea del menú.
* **`task_menu_interface.c`**: Implementa una **cola de eventos** (un buffer circular). Esta es la forma en que `task_sensor` se comunica con `task_menu` de manera desacoplada.
    * `put_event_task_menu()`: Añade un evento a la cola.
    * `get_event_task_menu()`: Extrae un evento de la cola.
* **`task_menu.c`**: Gestiona la lógica del menú interactivo.
    * Implementa una máquina de estados simple (IDLE, ACTIVE).
    * `task_menu_update()`: Comprueba si hay eventos en la cola (usando `any_event_task_menu()`). Si recibe un evento `EV_MEN_ENT_ACTIVE`, pasa al estado `ST_MEN_XX_ACTIVE`.
    * En el estado `ACTIVE`, usa un contador interno (`p_task_menu_dta->tick`) para actualizar periódicamente la pantalla LCD (cada `DEL_MEN_XX_MAX` ticks) con el valor de `g_task_menu_cnt`.
* **`task_menu_attribute.h`**: Define las estructuras de datos, estados (`task_menu_st_t`) y eventos (`task_menu_ev_t`) para la tarea del menú.
* **`display.c`**: Es el controlador (driver) de bajo nivel para la pantalla LCD (compatible con HD44780) en modo de 4 bits. Proporciona funciones para inicializar (`displayInit`), posicionar el cursor (`displayCharPositionWrite`) y escribir texto (`displayStringWrite`).
* **`stm32f1xx_it.c`**: Contiene los manejadores de interrupción. `SysTick_Handler` es el clave aquí, ya que llama a `HAL_IncTick()` y `HAL_SYSTICK_IRQHandler()`, lo que a su vez dispara `HAL_SYSTICK_Callback` en `app.c`.

---

## Evolución de las Variables

A continuación, se detalla la evolución de las variables solicitadas.

### Nota importante sobre `g_task_test_tick_cnt`

La variable `g_task_test_tick_cnt` **no existe** en ninguno de los archivos de código fuente proporcionados.

Existen variables con nombres similares que sí se utilizan:
* `g_app_tick_cnt`: Controla el bucle principal del scheduler en `app_update`.
* `g_task_sensor_tick_cnt`: Controla la ejecución de la lógica interna de `task_sensor_update`.
* `g_task_menu_tick_cnt`: Controla la ejecución de la lógica interna de `task_menu_update`.

**Evolución de estos contadores de Ticks:**
* **Unidad:** Ticks. Asumiendo una configuración estándar de SysTick en HAL, 1 tick equivale a **1 milisegundo (ms)**.
* **Inicio (`app_init`)**: Todos estos contadores se inicializan a `G_APP_TICK_CNT_INI` (que es `0ul`).
* **Evolución (en `HAL_SYSTICK_Callback`)**: Los tres contadores (`g_app_tick_cnt`, `g_task_sensor_tick_cnt`, `g_task_menu_tick_cnt`) se **incrementan en 1** cada vez que ocurre una interrupción de SysTick (cada 1 ms).
* **Uso (en `app_update`, `task_sensor_update`, `task_menu_update`)**: `app_update` "consume" (decrementa) `g_app_tick_cnt` para ejecutar el ciclo. Las tareas `task_sensor` y `task_menu` consumen sus propios contadores (`g_task_sensor_tick_cnt` y `g_task_menu_tick_cnt`) para ejecutar sus máquinas de estado.

### `g_app_runtime_us`

* **Unidad:** Microsegundos ($\mu$s).
* **Inicio (`app_init`)**: Esta variable es global y no se inicializa explícitamente en `app_init`, por lo que su valor inicial es **0**.
* **Evolución (`app_update`)**:
    1.  Cuando `app_update` se activa por un tick (es decir, `g_app_tick_cnt > 0`), lo primero que hace dentro del bucle `while` es **resetear esta variable a 0** (`g_app_runtime_us = 0;`).
    2.  Luego, el código entra en un bucle `for` para ejecutar todas las tareas (`task_sensor_update` y `task_menu_update`).
    3.  Después de que *cada* tarea se ejecuta, se mide su tiempo de ejecución (`cycle_counter_time_us`).
    4.  Este tiempo se **acumula** en `g_app_runtime_us` (`g_app_runtime_us += cycle_counter_time_us;`).
    5.  Al final del bucle `for`, `g_app_runtime_us` contiene la **suma total del tiempo de CPU** (en $\mu$s) que tomaron *todas* las tareas en ejecutarse durante ese tick específico.
    6.  Este valor se mantiene hasta que `app_update` se activa por el *siguiente* tick, momento en el que se resetea a 0 nuevamente.

### `task_dta_list[index].WCET`

* **Unidad:** Microsegundos ($\mu$s).
* **Inicio (`app_init`)**: En `app_init`, hay un bucle `for` que recorre todas las tareas. Para cada tarea (`index`), su `WCET` se inicializa a `TASK_X_WCET_INI` (que es `0ul`).
* **Evolución (`app_update`)**:
    1.  Dentro del bucle `for` de `app_update`, después de que una tarea (ej. `index = 0` para `task_sensor`) se ejecuta, se mide su tiempo de ejecución (`cycle_counter_time_us`).
    2.  El código compara este tiempo de ejecución *actual* con el valor *almacenado* en `task_dta_list[index].WCET`.
    3.  **Si el tiempo actual es mayor** que el `WCET` almacenado, el `WCET` se **actualiza** al nuevo valor más alto (`task_dta_list[index].WCET = cycle_counter_time_us;`).
    4.  Si el tiempo actual es menor o igual, el `WCET` no cambia.
    * **En resumen**: Esta variable actúa como un "marcador de agua alta" (high-water mark). Almacena el **Peor Tiempo de Ejecución (Worst-Case Execution Time)** que se haya medido para esa tarea específica (`index`) desde que se encendió el dispositivo.