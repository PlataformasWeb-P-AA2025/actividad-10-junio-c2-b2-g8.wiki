##  `hello.py`

El archivo `hello.py` se ejecuta a través de la **CGI** (Common Gateway Interface) y su función principal es:

- **Mostrar un saludo personalizado** en una página web.

Cuando un usuario visita la página sale lo siguiente:


<img width="1920" alt="Screenshot 2025-06-10 at 9 08 15 am" src="https://github.com/user-attachments/assets/68583883-43b7-45a1-8ab7-43cbffa000d1" />


Esto funciona debido al formulario HTML que aparece en la misma página. Al escribir un nombre y presionar “Enviar”, el mismo archivo `hello.py` lo recibe y lo muestra incluyendo ahora el nombre ingresado.


Para esta parte: 

```python
import cgi
```

Aquí se **importa la librería CGI** de Python, que permite que el script **reciba datos desde un formulario web** (como el nombre que el usuario escribe).

En la parte de:

```python
# Establece el encabezado para indicar que se trata de contenido HTML
print("Content-Type: text/html; charset=UTF-8")  # Especificar UTF-8
print()  # Salto de línea necesario
```

Se establece el tipo de contenido que se enviara hacia el navegador web, es decir que cuando un navegador acceda a este archivo, espera recibir esta información diciendo que el contenido será **HTML**, que se usará la codificación **UTF-8** para los caracteres y el segundo `print()` separa el encabezado del contenido real. 


En esta parte:

```python
form = cgi.FieldStorage()
name = form.getvalue('name', 'Invitado')
```

Se **busca si el usuario escribió su nombre** en el formulario:

* `form = cgi.FieldStorage()` permite acceder a los datos enviados por el formulario.
* `form.getvalue('name', 'Invitado')` intenta obtener el valor del campo `name`.

  * Si no se encuentra (es decir, si es la primera vez que entras), se usa la palabra por defecto: **“Invitado”**.


En la parte html:

```python
print(f"""
<html>
<head><title>Ejemplo CGI</title></head>
<body>
    <h1>¡Hola, {name}!</h1>
    <p>Este es un ejemplo básico de un script CGI en Python.</p>
    <form method="GET" action="hello.py">
        <label for="name">Escribe tu nombre: </label>
        <input type="text" id="name" name="name">
        <input type="submit" value="Enviar">
    </form>
</body>
</html>
""")
```

Aquí el script **imprime una página web completa** (HTML) que:

1. Muestra un título grande con el mensaje **“¡Hola, \[nombre]!”**.
2. Tiene un párrafo explicando que es un ejemplo CGI.
3. Incluye un **formulario** para escribir tu nombre:

   * El formulario envía la información de vuelta a `hello.py` usando el método `GET`.
   * El navegador recarga la página mostrando el saludo con el nombre que escribiste.


Evidéncia:

<img width="837" alt="Screenshot 2025-06-10 at 9 16 26 am" src="https://github.com/user-attachments/assets/e2609fdd-9d1a-4f4b-a472-fd04b0d4ce81" />



Hay algunos problemas en cuanto al uso de CGI:

* Todo esta mezclado en un solo archivo y complica la modularidad e independencia del codigo.
* En hello.py están juntas la lógica, el diseño (HTML) y la interacción con el usuario. Esto hace que el código sea:
   * Difícil de entender,
   * Complicado de modificar,
   * Propenso a errores.

