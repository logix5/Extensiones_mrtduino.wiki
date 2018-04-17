<!DOCTYPE html>
<html>
<body class="stackedit">
  
**Nombre de la extensión:** Extension_LCDI2C_mrtduino

**Descripción general:** Esta extensión nos permite programar una pantalla lcd mediante el bus I2C utilizando sólo dos cables, además de los dos de alimentación. Si optáramos por conectar la pantalla directamente a la placa, tendríamos que utilizar un mayor número de cables. 
***

## Descripción de los bloques
<p><img src="https://lh3.googleusercontent.com/Ob7ukKpUPfhwdAt9bwGFnxbQg96rfkzEmYu2YlZ_2HuE7u0byK-sFtM9qlKATNQc80i9dAzv8NiN" alt="enter image description here"></p>
<p>Inicializa la pantalla indicando la dirección de memoria que tiene asignada y configurando el número de líneas y caracteres del que dispone nuestra pantalla. Importante: los puertos de conexionado son fijos siendo estos los siguientes: SDA (I2C) de la pantalla LCD -> Port 13 de la placa (pin S), SCL (I2C) de la pantalla LCD -> Port 14 de la placa (pin S).</p>
<p><img src="https://lh3.googleusercontent.com/gf3A-BKVAhLVvwItvJqb25dvXtJDTs2CwLCKeBuSP_f96YDB0h23Xb5u8fyRq6bvLZlYU7A5yw--" alt="enter image description here"><br>
Enciende o apaga la luz del fondo de la pantalla.</p>
<p><img src="https://lh3.googleusercontent.com/DfxrsJntzlgCfbkIBnfpk2l7xbHU9A24xxjE5R74cvUDEMcY0VoFzQ4wPLl1JmMt8e5WyiCiji23" alt="enter image description here"></p>
<p>Permite escribir un texto en la pantalla a partir de una determinada posición (línea y columna).</p>
<p><img src="https://lh3.googleusercontent.com/0MvWJe3SUf6FKbNuuqPskE8YSWnkKFiNv1FI4GEuvLKaSRSU0ADDYXZ2vH7rd6PIHBO9N_fbjkWZ" alt="enter image description here"><br>
"Limpia" el contenido de la pantalla. Es importante utilizar este bloque antes de realizar una nueva escritura.</p>
<p><img src="https://lh3.googleusercontent.com/wm8hVY7dsZdN1GoJ1OJRgA7ugLuME5okUbuhweVDIm03aioCdee8TMD9x62OSDs8G-IzDLIL2CYf" alt="enter image description here"><br>
Desplaza la ventana de visualización produciendo un efecto de desplazamiento del texto mostrado por la pantalla de un espacio hacia la derecha, manteniendo el cursor en su posición actual. Resulta de gran utilidad cuando se trata de frases demasiado largas o cuando se desea realizar un scroll en ese sentido.</p>
<p><img src="https://lh3.googleusercontent.com/eBhl8oxNsF4_idEumJC00UlFT_xov3kfn5ZYYrTgEFr_6i2OkYPgmDRbOy2NQoZrxakxICnWAuL6" alt="enter image description here"><br>
Desplaza la ventana de visualización produciendo un efecto de desplazamiento del texto mostrado por la pantalla de un espacio hacia la izquierda, manteniendo el cursor en su posición actual. Resulta de gran utilidad cuando se trata de frases demasiado largas o cuando se desea realizar un scroll en ese sentido.</p>
<p><img src="https://lh3.googleusercontent.com/8NFCBvoF1j0THjk-0Qdj5kJe5k8gj68QL3TOJfQAsyLb4Afff3V_bCzzAQHd6Nq5QY-UlAZMhyYX" alt="enter image description here"><br>
Permite realizar varias operaciones con el cursor: mostrarlo, ocultarlo, hacer que parpadee...</p>

***

## Ejemplo
Escribir *Bienvenidos robots* en el display con el siguiente formato: *Bienvenidos* en la fila 1 y *robots* en la fila 2.

![enter image description here](https://lh3.googleusercontent.com/1d5DCOJO2cQzvIP9kqQIe05-ueYUWjow4fvGzo3RGDFaD2td4UsXmMdAr9MPmvhvR9CsaoMDB7hH)
</div>
</body>
</html>
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>