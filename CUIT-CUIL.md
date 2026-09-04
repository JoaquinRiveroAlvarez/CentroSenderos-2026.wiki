Requisitos de validaciónLongitud exacta: 
Debe contener exactamente 11 dígitos numéricos (sin contar los guiones).
Estructura base: Los primeros 2 dígitos corresponden al prefijo (como 20, 23, 27 o 30), los 8 siguientes al cuerpo central (número de documento en personas físicas) y el último es el verificador.
Algoritmo Módulo 11: Se multiplican los primeros 10 dígitos por la secuencia de pesos [5, 4, 3, [2], 7, 6, 5, 4, 3, 2], se suman los productos y se calcula el resto de dividir la suma por 11 para contrastarlo con el dígito final.