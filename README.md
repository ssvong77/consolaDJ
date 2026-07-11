# Thai Producciones - Dual Console Pro

Sistema de control de audio profesional desarrollado para la gestión de mezclas y reproducción de listas de audio en tiempo real. Este proyecto está diseñado para ofrecer un entorno de trabajo similar a una cabina de DJ, permitiendo la gestión independiente de dos consolas de audio.

## Características Principales

- **Doble Consola Independiente:** Control total de reproducción (Play, Pause, Stop, Prev, Next) para dos canales separados.
- **Enganche Automático (Auto-Mix):** Sistema inteligente de transición que permite enlazar el final de un tema en una consola con el inicio de otro en la consola opuesta, configurable mediante un *slider* de tiempo (0 a 60 segundos).
- **Reproducción Continua:** Lógica de avance automático para cada lista individual cuando el enganche automático está desactivado.
- **Gestión de Listas:** Posibilidad de cargar múltiples archivos de audio, reordenar los temas en tiempo real y limpiar listas.
- **Control de Volumen:** Ajuste de ganancia independiente para cada canal.
- **Interfaz Profesional:** Diseño responsivo basado en **Bootstrap**, con un estilo oscuro optimizado para ambientes de baja iluminación.

## Tecnologías Utilizadas

- **HTML5 / CSS3:** Estructura y estilos personalizados.
- **JavaScript (ES6+):** Lógica central de gestión de audio y estados.
- **Bootstrap 5:** Framework para el diseño responsivo y componentes de interfaz.
- **Web Audio API:** Gestión de los elementos de audio.

## Instrucciones de Uso

1. **Carga de Archivos:** Selecciona los archivos de audio en cada consola mediante el botón de carga.
2. **Control de Enganche:** 
   - Ajusta el *slider* para determinar cuántos segundos antes del final del tema deseas realizar el cambio.
   - Activa el interruptor **"Activar Enganche Automático"** para permitir la transición entre consolas.
3. **Control Manual:** Con el enganche desactivado, cada consola reproducirá su lista de forma lineal y automática, permitiéndote realizar mezclas manuales precisas.
4. **Orden de Temas:** Utiliza los botones ▲ y ▼ en cada lista para ajustar el orden de reproducción según lo necesites durante tu sesión.

## Autor

Proyecto desarrollado como sistema de gestión administrativa y técnica para **Thai Producciones**.

---

*Desarrollado con herramientas web modernas para un rendimiento óptimo en navegadores de escritorio.*
