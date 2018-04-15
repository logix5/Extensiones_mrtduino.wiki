<!DOCTYPE html>
<html>
<body class="stackedit">
  
**Nombre de la extensión:** Extension_LCDI2C_mrtduino

**Descripción general:** Esta extensión nos permite poder controlar una pantalla lcd mediante el bus I2C usando solo dos cables, a parte de los dos de la alimentación, en vez de todos los que tendríamos que usar conectandola directamente a la placa.

***

## Descripción de los bloques
<p><img src="https://lh3.googleusercontent.com/Ob7ukKpUPfhwdAt9bwGFnxbQg96rfkzEmYu2YlZ_2HuE7u0byK-sFtM9qlKATNQc80i9dAzv8NiN" alt="enter image description here"></p>
<p>Este bloque nos permite inicializar la pantalla indicando la dirección de memoria que tiene asignada y configurando el número de líneas y caracteres que dispone nuestra pantalla.Importante, aquí los puertos a usar son fijos, el pin SDA del LCD I2C va al puerto 13 (pin S) y el pin SCL de LCD I2C al puerto 14 (pin S) de la placa</p>
<p><img src="https://lh3.googleusercontent.com/gf3A-BKVAhLVvwItvJqb25dvXtJDTs2CwLCKeBuSP_f96YDB0h23Xb5u8fyRq6bvLZlYU7A5yw--" alt="enter image description here"><br>
Este bloque sirve para encender o apagar la luz de fondo de la pantalla.</p>
<p><img src="https://lh3.googleusercontent.com/DfxrsJntzlgCfbkIBnfpk2l7xbHU9A24xxjE5R74cvUDEMcY0VoFzQ4wPLl1JmMt8e5WyiCiji23" alt="enter image description here"></p>
<p>Este bloque nos permite escribir en la pantalla y seleccionar la línea y columna en la que va a empezar a escribir lo seleccionado.</p>
<p><img src="https://lh3.googleusercontent.com/0MvWJe3SUf6FKbNuuqPskE8YSWnkKFiNv1FI4GEuvLKaSRSU0ADDYXZ2vH7rd6PIHBO9N_fbjkWZ" alt="enter image description here"><br>
Este bloque limpia la pantalla de lo que había puesto anteriormente, es importante cada vez que se quiere escribir algo nuevo limpiar la pantalla para evitar problemas.</p>
<p><img src="https://lh3.googleusercontent.com/wm8hVY7dsZdN1GoJ1OJRgA7ugLuME5okUbuhweVDIm03aioCdee8TMD9x62OSDs8G-IzDLIL2CYf" alt="enter image description here"><br>
Este bloque nos permite mover el texto de toda la pantalla un espacio hacia la derecha, esto es útil para cuando tengas frases que no entran dentro de la pantalla o quieras hacer un scroll en ese sentido. Muy importante lo que realmente realiza esta función es mover la ventana de visualización, el cursor permanece donde se le haya indicado.</p>
<p><img src="https://lh3.googleusercontent.com/eBhl8oxNsF4_idEumJC00UlFT_xov3kfn5ZYYrTgEFr_6i2OkYPgmDRbOy2NQoZrxakxICnWAuL6" alt="enter image description here"><br>
Este bloque es similar al anterior, lo único que el desplazamiento es hacia la izquierda.</p>
<p><img src="https://lh3.googleusercontent.com/8NFCBvoF1j0THjk-0Qdj5kJe5k8gj68QL3TOJfQAsyLb4Afff3V_bCzzAQHd6Nq5QY-UlAZMhyYX" alt="enter image description here"><br>
Este bloque nos permite realizar varias operaciones con el cursor, podemos: mostrarlo, esconderlo, hacer que parpadee o que no.</p>

***

## Ejemplo
Escribe *Bienvenidos robots* en el display. *Bienvenidos* en la fila 1 y *robots* en la fila 2

![enter image description here](https://lh3.googleusercontent.com/1d5DCOJO2cQzvIP9kqQIe05-ueYUWjow4fvGzo3RGDFaD2td4UsXmMdAr9MPmvhvR9CsaoMDB7hH)
</div>
</body>
</html>
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>