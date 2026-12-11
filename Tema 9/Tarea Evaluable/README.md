# Feria Linux · ¿A quién le recomendarías tu distribución?
**1.º SMR · Sistemas Operativos Monopuesto · Trabajo individual · 7 horas**

El centro quiere reutilizar varios ordenadores. Una alumna necesita preparar trabajos, la biblioteca quiere un puesto de consulta y el club de informática busca un escritorio para sus talleres. Elige a uno de esos clientes o propón otro. Tu encargo es entregarle un equipo listo para usar y enseñarle algo que pueda hacer con él desde el primer día.

## Elige tu distribución
Consulta el [catálogo de distribuciones](CATALOGO.md). Podéis coincidir en la distribución y atender a clientes diferentes. Todas las opciones permiten obtener un 10. Usarás VirtualBox en Windows y trabajarás sobre un disco virtual nuevo.

## Las siete horas
| Hora | Qué harás | Antes de terminar |
|---|---|---|
| 1 | Elige cliente y distribución, localiza los requisitos, descarga la ISO y diseña la VM. | Enseña a un compañero tu decisión y escucha una pregunta sobre ella. |
| 2 | Monta la ISO, omite la instalación desatendida y sigue el instalador. | Guarda las decisiones de idioma, disco y cuenta antes de confirmar. |
| 3 | Completa el primer arranque, revisa disco y archivos y comprueba las actualizaciones. | Apaga, retira la ISO y arranca desde el disco virtual. |
| 4 | Configura el puesto y prepara la misión del cliente. | Otra persona prueba la misión siguiendo tus instrucciones. |
| 5 | Redacta el manual, incorpora capturas y ensaya tu demostración. | Entrega un borrador a un compañero para que señale un paso ambiguo. |
| 6 | Primera ronda de demostraciones. | Quienes visitan prueban o preguntan y dejan una observación concreta. |
| 7 | Segunda ronda, últimas mejoras y entrega. | Completa la frase «Ahora sé…» con algo que has hecho tú. |

## Los cuatro encargos
1. **Defiende tu elección.** Identifica distribución, edición, escritorio, versión y arquitectura. Enlaza la descarga y los requisitos oficiales. Compara los recursos publicados con la RAM, CPU y disco que asignas. Si el proyecto no publica un mínimo, indícalo y explica cómo comprobarás que funciona. Anota qué recursos quedan para Windows.
2. **Instala y explica el arranque.** Usa NAT y un disco virtual nuevo. Comprueba el tamaño y nombre del disco antes de confirmar el particionado automático. Registra el modo de firmware, idioma, teclado, zona horaria, cuenta y nombre del equipo. Dibuja con flechas el recorrido desde el encendido hasta el escritorio y explica qué cambia al retirar la ISO. Compara tu instalación guiada con una desatendida e indica dos parámetros que dejarías preparados para instalar diez equipos.
3. **Entrega un puesto que sirva para algo.** Identifica la partición o volumen que contiene la raíz, su sistema de archivos y el gestor de ficheros. Explica qué formato propondrías para llevar a Windows un fichero de 6 GB en un USB y por qué. Comprueba las actualizaciones, aplica las disponibles que permita la sesión y registra el resultado. Realiza dos ajustes relacionados con tu cliente. Completa una misión de principio a fin, por ejemplo abrir una plantilla de préstamo, rellenarla y guardar la ficha en la carpeta de la biblioteca. Reinicia y comprueba que la ficha sigue allí.
4. **Investiga y enséñalo.** Responde a una pregunta que amplíe el temario mediante una pequeña prueba. Por ejemplo, ¿qué diferencia de memoria observas antes y después de abrir la aplicación del cliente? Anota cómo lo has medido, los dos resultados y una conclusión limitada a tu VM. En tu turno dispones de tres minutos para presentar al cliente, demostrar la misión y explicar un hallazgo. Después responderás a una pregunta técnica de un minuto.

## Qué entregar
Entrega un manual individual en Markdown o PDF. Como referencia, bastan 3–5 páginas o su equivalente. Si eliges Markdown, entrega también la carpeta de imágenes y usa rutas relativas. Conserva la VM para la feria.

| Apartado del manual | Lo que tu lector debe poder averiguar |
|---|---|
| Encargo y ficha técnica | Para quién es, qué necesita y por qué elegiste esa edición y esos recursos. |
| Instalación reproducible | En qué orden actuar, qué disco seleccionar y qué parámetros introducir. |
| Comprobaciones | Cómo verificaste el arranque, el almacenamiento, las actualizaciones y la persistencia. |
| Guía rápida del cliente | Qué dos ajustes hiciste y cómo repetir la misión en tres o cuatro pasos. |
| Prueba y revisión | Pregunta investigada, resultados, comentario del compañero y mejora que incorporaste. Si todo salió bien, cuenta una comprobación que te ayudó a evitar un error. |
| Fuentes | Título y enlace a la descarga, requisitos y documentación que realmente utilizaste. |

Incluye **cinco capturas propias comentadas**: recursos de la VM, selección del disco en el instalador, escritorio arrancado con la ISO retirada (puedes mostrar el menú de dispositivos de VirtualBox), almacenamiento con la raíz identificada y resultado de la misión. Añade bajo cada una qué demuestra y cómo lo sabes. Oculta contraseñas y datos personales. Si falla la demo en directo, usa tus capturas y explica qué comprobarías primero.

## Cómo se puntúa
Elección y recursos **1,5** · Instalación y arranque **2** · Almacenamiento y ficheros **1,5** · Configuración y misión **1,5** · Manual **1,5** · Investigación **1** · Exposición individual **1**. La estética de las diapositivas y la popularidad de la distro no dan puntos. Puedes exponer directamente desde la VM.
