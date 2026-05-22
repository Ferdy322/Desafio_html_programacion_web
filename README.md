# Plataforma del Desafio De Programacion Web
Para construir este proyecto se utilizaron las tres herramientas fundamentales de la web, manteniéndolas lo más limpias y sencillas posible:
1. **HTML5 (La Estructura):** Es el esqueleto de la página. Se usaron etiquetas organizadas como `<form>` para los formularios, e `<input>` para que puedas escribir los números.
2. **CSS3 (El Diseño - Flexbox):** Es la capa de pintura. Usamos un sistema llamado **Flexbox** que acomoda las tarjetas de forma automática: si entras desde un celular se ven una abajo de la otra, y en una computadora se acomodan lado a lado.
3. **JavaScript Nativo (El Cerebro):** Es el encargado de hacer los cálculos. Lee los números que escribes, hace las operaciones matemáticas y te muestra el resultado en la pantalla sin necesidad de recargar la página.
## Explicacion de funcionamiento

###  1. Ejercicio 1
**¿Qué hace?** Imagina que dejas una taza de café hirviendo sobre tu mesa. Este simulador calcula qué tan rápido se va a enfriar el café dependiendo del tiempo que pase y qué tan fría esté tu habitación.

**¿Cómo funciona por dentro?**
* El "cerebro" (JavaScript) usa el comando `document.getElementById` para "atrapar" los números que pusiste (temperatura inicial, el clima del cuarto, el tiempo, etc.).
* Utiliza una función matemática interna llamada `Math.exp()` para calcular la caída exponencial de la temperatura.
* Al final, con `Math.round()`, borra los decimales molestos y te da un número entero y limpio (por ejemplo: `59 °C`).

### 🎰 2. Calculadora de Combinaciones (Caso Sorteo)
**¿Qué hace?** ¿Te has preguntado cuántas posibilidades existen de ganar la lotería? Este simulador calcula cuántas combinaciones distintas puedes armar al sacar fichas de dos cajas diferentes.

**¿Cómo funciona por dentro?**
* **El truco del Factorial ($!$):** Para calcular combinaciones se necesita una operación matemática llamada "factorial" (multiplicar un número por todos los anteriores, por ejemplo: $4! = 4 \times 3 \times 2 \times 1$). Como JavaScript no tiene un botón de "factorial", **programamos una función propia** que hace este bucle de multiplicaciones automáticamente.
* **Validación de seguridad:** Si intentas hacer trampa y le pides al sistema que elija 5 números de una caja donde solo hay 3, el sistema se dará cuenta de que es imposible ($r > n$) y te mostrará un mensaje de error en color rojo.
* Multiplica las opciones de ambos grupos y te muestra el total con puntos de miles para que sea fácil de leer (ejemplo: `175.223.510`).

---

## 📁 Archivos del proyecto

* `index.html` - Contiene las cajas de texto, los botones y las fórmulas matemáticas en JavaScript.
* `styles.css` - Contiene los colores oscuros, los bordes azules y los botones verdes al estilo Steam.
* `README.md` - Esta guía explicativa (el archivo que estás leyendo).

---

## 🧑‍💻 Autor
* **Ferdy Encinas Amoraga** - [Ferdy322](https://github.com/Ferdy322)