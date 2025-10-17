Aquí tienes un análisis y explicación del funcionamiento de los archivos `board.h`, `dwt.h` y `systick.c`.

---

## `board.h`

Este archivo es un **archivo de cabecera de abstracción de hardware (Hardware Abstraction Layer - HAL)**. Su propósito principal es definir macros que mapean componentes físicos (como botones y LEDs) a los pines y puertos específicos del microcontrolador para una placa de desarrollo determinada.

### Funcionamiento

1.  **Selección de Placa**: El archivo define un macro principal llamado `BOARD` (en este caso, `(NUCLEO_F103RC)`).
2.  **Compilación Condicional**: Utiliza directivas de preprocesador (`#if`, `#endif`) para incluir bloques de código *solo* si coinciden con la placa seleccionada. Por ejemplo, el bloque `#if ((BOARD == NUCLEO_F103RC) || ...)` se activará.
3.  **Mapeo de Pines**: Dentro del bloque activo, se definen alias para los pines. Por ejemplo:
    * `BTN_ENT_PIN` se mapea a `D10_Pin`.
    * `BTN_ENT_PORT` se mapea a `D10_GPIO_Port`.
    * `LED_A_PIN` se mapea a `LD2_Pin`.
4.  **Definición de Lógica**: También define el estado "activo" del componente. Por ejemplo:
    * `BTN_ENT_PRESSED` se define como `GPIO_PIN_RESET`. Esto significa que el botón está **activo en bajo** (conectar el pin a GND registra una pulsación).
    * `LED_A_ON` se define como `GPIO_PIN_SET`. Esto significa que el LED es **activo en alto** (poner el pin en 1 enciende el LED).

**En resumen**: `board.h` permite que el resto del código (como `task_sensor.c`) se escriba de forma genérica (usando `BTN_ENT_PIN`), y este archivo se encarga de "traducir" ese nombre genérico al pin físico real de la placa que se está usando.

---

## `dwt.h`

Este archivo es una utilidad para acceder al **contador de ciclos del CPU** a través de la unidad **DWT (Data Watchpoint and Trace)** del procesador ARM Cortex.

El DWT incluye un registro (`DWT->CYCCNT`) que se incrementa con cada ciclo de reloj del CPU. Esto proporciona una forma extremadamente precisa de medir el tiempo de ejecución del código, con una resolución mucho más alta que el temporizador SysTick (que generalmente interrumpe cada 1ms).

### Funciones Principales

Todas las funciones están definidas como `static inline` para minimizar la sobrecarga (overhead) al llamarlas.

* **`cycle_counter_init()`**: Activa la unidad DWT y habilita el contador de ciclos (`CYCCNTENA`) para que comience a contar. `app.c` llama a esto durante la inicialización.
* **`cycle_counter_reset()`**: Reinicia el contador de ciclos a `0`. `app.c` lo llama justo antes de ejecutar una tarea.
* **`cycle_counter_get()`**: Devuelve el valor "en crudo" del contador de ciclos (cuántos ciclos de CPU han pasado desde el último reinicio).
* **`cycle_counter_get_time_us()`**: Esta es la función clave utilizada en `app.c`. Lee el contador de ciclos en crudo (`DWT->CYCCNT`) y lo convierte a **microsegundos ($\mu$s)**. Lo hace dividiendo el número de ciclos por la frecuencia del sistema en MHz (calculada como `SystemCoreClock / 1000000`).

**En resumen**: `dwt.h` proporciona las herramientas de "cronómetro" de alta precisión que `app.c` usa para medir el tiempo de ejecución (`WCET` y `g_app_runtime_us`) de cada tarea.

---

## `systick.c`

Este archivo implementa una función de **retraso (delay) bloqueante** con precisión de **microsegundos ($\mu$s)**, utilizando directamente el temporizador SysTick.

### Funcionamiento de `systick_delay_us(uint32_t delay_us)`

Mientras que la función `HAL_Delay()` (basada en el *tick* de interrupción de SysTick) ofrece retrasos en milisegundos, el protocolo de periféricos como las pantallas LCD (usado en `display.c`) requiere retrasos mucho más cortos y precisos (ej. 37 $\mu$s).

Esta función logra esto de la siguiente manera:

1.  **Espera Activa (Blocking)**: La función entra en un bucle `while(1)` que "congela" la ejecución del programa hasta que haya transcurrido el tiempo deseado.
2.  **Lectura Directa**: En lugar de esperar interrupciones, lee directamente el registro `SysTick->VAL`. Este es un contador de 24 bits que *cuenta hacia abajo* desde un valor de recarga (`SysTick->LOAD`) hasta 0.
3.  **Cálculo de Tiempo**:
    * Calcula el número total de *ciclos de reloj* que debe esperar (`target`) basado en los microsegundos solicitados y la velocidad del reloj del sistema (`SystemCoreClock`).
    * Lee el valor inicial del contador (`start`).
    * Dentro del bucle, lee el valor actual (`current`) y calcula cuántos ciclos han transcurrido (`elapsed`).
4.  **Manejo de Desbordamiento (Wrap-around)**: El código maneja correctamente el caso en que el contador llega a 0 y se recarga.
    * Si `current <= start`, el contador no se ha reiniciado (ej. `start`=50000, `current`=40000), entonces `elapsed = start - current`.
    * Si `current > start`, el contador pasó por 0 y se recargó (ej. `start`=1000, `current`=59000). El tiempo transcurrido se calcula usando el valor de recarga: `elapsed = SysTick->LOAD + start - current`.
5.  **Salida**: El bucle se rompe (y la función termina) cuando `elapsed >= target`.

**En resumen**: `systick.c` proporciona una función de "espera activa" (bloqueante) esencial para implementar protocolos de comunicación de bajo nivel (como el del LCD en `display.c`) que requieren pausas precisas en el rango de microsegundos.