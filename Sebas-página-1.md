# Informe de Prácticas por Sebastián Meilán Bereciartúa

## Librerías encontradas
*  ### OpenCV

<section class="excerpt" markdown="1">
<p align="justify">

Librería proporcionada por <b>Proconsi</b>. <i>Open Source</i>, incluye múltiples algoritmos diferentes para el 
tratamiento de imágenes; el módulo principal se llama <i>imgproc</i> que incluye métodos tanto lineales como no
lineales para el procesamiento de imágenes.  
  
<b>OpenCV</b> utiliza el algoritmo de <i>Viola & Jones</i> para la detección de objetos (caras en este caso), que,
por lo que he podido encontrar en internet es el más recomendado a la hora de realizar proyectos de este
tipo. Se necesitará un Clasificador entrenado para poder diferenciar rostros, este busca <i>Haar-Like
Features</i> con diferentes formas para identificar los objetos buscando estas combinaciones eligiendo las más 
significativas para que formen parte del clasificador. Entonces, cuando quiere identificar un objeto el algoritmo
aplica los clasificadores y si todos devuelven un valor positivo considerará que hay una coincidencia. El problema 
de este algoritmo es que requiere que las caras estén de frente y con una luz decente para asegurar que el
resultado sea correcto.  
  
El algoritmo de <i>Viola & Jones</i> aplica además un algoritmo para mejorar su rendimiento a la hora de encontrar 
objetos a los que aplicar su algoritmo para la detección facial, este algoritmo se llama <i>AdaBoost</i>.
</p>
</section>

Además **OpenCV** proporciona clasificadores ya entrenados en formato _xml_ desde un [repositorio de Github](https://github.com/opencv/opencv/tree/master/data/haarcascades).

<section class="excerpt" markdown="1">
<p align="justify">

Por lo que he encontrado, esta librería necesita que las imágenes estén en blanco y negro para poder realizar 
la detección, por suerte cuenta con un método que convierta la imagen de _RGB_ a escala de grises de
por si `cv2.cvtColor(img, cv2.COLOR_BGR2GRAY)`.
</p>
</section>

#### OpenCV no es suficiente para identificar a quién corresponde cada rostro, por lo tanto necesitamos otra librería, por ejemplo:

* ### Face_Recognition
<section class="excerpt" markdown="1">
<p align="justify">
Esta librería está especialmente diseñada para imágenes de humanos.
Incluye métodos que genera en base a una imagen un <i>array de
encodings</i> (<i>face_encodings</i>) de los rostros que contiene (características
únicas de cada uno de ellos). Después sería comparar los <i>encoding</i> de
los rostros que tenemos para buscar con los que aparecen en la imagen
que queremos buscarlos con el método `compare_faces` y devolvería un
valor tipo <i>boolean</i> en función de si encuentra la cara dentro de la <i>pool</i>
de caras que le proporcionamos.
</p>
</section>

* ### Animetrics
<section class="excerpt" markdown="1">
<p align="justify">
<b>Animetrics</b> cuenta con varios productos relacionados con la Inteligencia Artificial,
 entre ellos encontramos un algoritmo para reconocimiento facial tanto en 3D como en 
2D en imágenes.  

Desde su página web podemos probar el producto en una versión “<i>Demo</i>” con unas imágenes 
de prueba que nos proporcionan directamente. Como vemos, el software busca dentro de una 
serie de candidatos y devuelve el que tenga la mayor coincidencia como resultado.
</p>
</section>

* ### Scikit-Image
<section class="excerpt" markdown="1">
<p align="justify">
He encontrado varias implementaciones de clasificadores de de tipo <i>Haar</i> para detectar caras 
y poder diferenciarlas utilizando clasificadores. Tiene buenos resultados aunque resulta un 
poco más lenta que <i>Face_Recognition</i> por lo que veo en las demos.
</p> 
</section>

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