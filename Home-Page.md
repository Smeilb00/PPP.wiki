# Informe de Prácticas por Sebastián Meilán Bereciartúa

## Librerías encontradas
*  ### OpenCV

Librería proporcionada por **Proconsi**. _Open Source_, incluye múltiples
algoritmos diferentes para el tratamiento de imágenes; el módulo
principal se llama _imgproc_ que incluye métodos tanto lineales como no
lineales para el procesamiento de
imágenes.  
  
**OpenCV** utiliza el algoritmo de _Viola & Jones_ para la detección de objetos (caras en este caso), que,
por lo que he podido encontrar en internet es el más recomendado a la hora de realizar proyectos de este
tipo. Se necesitará un Clasificador entrenado para poder diferenciar rostros, este busca _Haar-Like
Features_ con diferentes formas para identificar los objetos buscando estas combinaciones eligiendo las más 
significativas para que formen parte del clasificador. Entonces, cuando quiere identificar un objeto el algoritmo
aplica los clasificadores y si todos devuelven un valor positivo considerará que hay una coincidencia. El problema 
de este algoritmo es que requiere que las caras estén de frente y con una luz decente para asegurar que el
resultado sea correcto.  
  
El algoritmo de _Viola & Jones_ aplica además un algoritmo para mejorar su rendimiento a la hora de encontrar 
objetos a los que aplicar su algoritmo para la detección facial, este algoritmo se llama _AdaBoost_.
  
Además **OpenCV** proporciona clasificadores ya entrenados en formato _xml_ desde un [repositorio de Github](https://github.com/opencv/opencv/tree/master/data/haarcascades).
  
Por lo que he encontrado, esta librería necesita que las imágenes estén en blanco y negro para poder realizar 
la detección, por suerte cuenta con un método que convierta la imagen de _RGB_ a escala de grises de
por si `cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)`.

#### OpenCV no es suficiente para identificar a quién corresponde cada rostro, por lo tanto necesitamos otra librería, por ejemplo:
* ### Face_Recognition
Esta librería está especialmente diseñada para imágenes de humanos.
Incluye métodos que genera en base a una imagen un _array de
encodings_ (`face_encodings`) de los rostros que contiene (características
únicas de cada uno de ellos). Después sería comparar los _encoding_ de
los rostros que tenemos para buscar con los que aparecen en la imagen
que queremos buscarlos con el método `compare_faces` y devolvería un
valor tipo _boolean_ en función de si encuentra la cara dentro de la _pool_
de caras que le proporcionamos.
  
* ### Animetrics
**Animetrics** cuenta con varios productos relacionados con la Inteligencia Artificial,
 entre ellos encontramos un algoritmo para reconocimiento facial tanto en 3D como en 
2D en imágenes.  
  
Desde su página web podemos probar el producto en una versión “_Demo_” con unas imágenes 
de prueba que nos proporcionan directamente. Como vemos, el software busca dentro de una 
serie de candidatos y devuelve el que tenga la mayor coincidencia como resultado.
  
* ### Scikit-Image
He encontrado varias implementaciones de clasificadores de de tipo _Haar_ para detectar caras 
y poder diferenciarlas utilizando clasificadores. Tiene buenos resultados aunque resulta un 
poco más lenta que _Face_Recognition_ por lo que veo en las demos.
    
* ### Otras Librerías
<section class="excerpt" markdown="1">
<p align="justify">
He encontrado más librerías y algoritmos pero creo que estas son las más destacables, además he 
encontrado bastante documentación sobre ellas y he podido probarlas mediante demos o archivos de 
prueba en mi equipo. Algunas:  
</p>
</section>
· Kairos  
· Lambda  
· Inferdo  
· Luxand  