Se debe implementar una aplicación de escritorio que permite el almacenamiento de 
galerías de imágenes para múltiples usuarios, con la posibilidad de reponerse a fallos y aplicando algoritmos 
de compresión. La aplicación debe ser implementada en C++ para Linux.

Una galería corresponde a un conjunto de imágenes. Cada usuario de GalleryTEC puede tener múltiples 
galerías y cada galería puede tener la cantidad de imágenes que el usuario desee. Los usuarios deben 
autenticarse al ingresar al sistema y solo pueden ver sus galerías y las imágenes de cada galería.

Al ingresar, el sistema debe mostrar al usuario el listado de galerías. Al seleccionar una galería, las imágenes 
de la galería deben visualizarse.

Encima de la imagen debe verse el nombre de la galería y debajo de la imagen debe verse el nombre de la imagen. La opción de Anterior permite ver la imagen anterior y la opción de Siguiente permite ver la imagen siguiente. La opción de Ver Metadata permite ver la metadata de la imagen. La metadata debe mostrarse en pantalla y permitir modificarla según la necesidad del usuario. En caso de que no haya metadata para la imagen se muestra el formulario vacío y permite al usuario ingresar la metadata correspondiente.

Las imágenes deben distribuirse en un arreglo de discos virtuales, por lo que debe implementarse una biblioteca o algún componente que permita controlar estos discos virtuales y que permita las operaciones de cualquier sistema de archivos: read, write, seek. Cada disco virtual equivale a una carpeta en el sistema de archivos y funciona como un RAID 5. El RAID debe implementarse con al menos cuatro discos.

Por ejemplo, suponga que se guarda una imagen de n bytes. La biblioteca recibe la llamada para escribir en el sistema de archivos, divide el archivo en tres bloques, calcula el bloque de paridad y para cada bloque crea un archivo en las carpetas de los discos virtuales. 

Para cada imagen se debe almacenar metadata. Dado lo anterior debe implementarse una base de datos usando MongoDB y que la aplicación desktop se conecte a esta base de datos para aspectos relacionados con la metadata de cada imagen. En la base de datos también debe guardarse la información de los usuarios 
con su respectiva contraseña. Todas las operaciones de la metadata deben realizarse directamente en la base de datos, es decir, no es permitido cargar la información de todas las galerías y todas las imágenes y gestionarlas desde la memoria de la aplicación. En memoria del programa solo se tendría la información de la metadata del usuario que se desea validar para que pueda ingresar o la metadata de la imagen actual.

Para cada imagen es necesario, como mínimo, gestionar la siguiente información de metadata: Nombre de la imagen, Autor, Año de creación, Tamaño, Descripción.

Para la información que se almacena en cada bloque de los discos del RAID (partes de la imagen) debe utilizarse el algoritmo de compresión Huffman Code. Cada vez que se desea acceder a esta información debe descomprimirse usando el mismo algoritmo.

En relación a la gestión de las galerías, la aplicación debe permitir:
* Agregar, editar o eliminar galerías. Si se elimina una galería, se eliminan todas las imágenes de la galería y se debe eliminar toda la metadata asociada a las imágenes de la galería.
* Agregar, editar o eliminar imágenes en las galerías. Cuando se elimina una imagen también debe eliminarse la metadata asociada a la imagen.
* Visualizar imagen. Para lo cual debe mostrar la imagen, aunque se pierda un disco (carpeta del RAID). Lo anterior haciendo uso de la técnica de XOR del RAID 5.

En relación con la metadata de cada imagen, la aplicación debe permitir:
*  Agregar metadata.
*  Consultar metadata.
*  Modificar metadata.