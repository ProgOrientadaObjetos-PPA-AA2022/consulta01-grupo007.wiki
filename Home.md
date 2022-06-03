# Bienvenidos a Python

Somos el grupo 007  conformado por Isaac Quezada Y Camilo López  y hoy les vamos a hablar sobre Python (Clases - Objetos - Constructores)

Python: Python permite varios paradigmas de programación, incluyendo la programación orientada a objetos (POO). La POO es una manera de estructurar el código que le hace especialmente efectivo organizando y reutilizando código.

Básicamente, los objetos se pueden considerar como tipos de datos con características propias que también pueden tener funcionalidades propias. Por ejemplo, un variable tipo string es un objeto que tiene algunas propiedades, como su longitud (len(str)) y al que se pueden aplicar funciones específicas, llamadas métodos. De forma similar podemos crear nuestros propios objetos con características (llamadas atributos) y métodos propios.Los objetos se definen usando clases (class()) y las variables que de definen en ella son propiedades comunes de ese objeto.

---------------------------------------------------------------------
Consideremos un objeto tipo estrella llamado Star, la clase sería así:

(# Creamos stars.py)

        class Star:
        «»»Clase para estrellas»»» tipo = «Estrella»

---------------------------------------------------------------------

Sin embargo, todos los objetos creados serán iguales. Podemos empezar incluyendo artributos propios de cada objeto creado, como su nombre, por ejemplo:

::
class Star:
        «»»Clase para estrellas»»»

        def __init__(self, name):
        self.name = name

(# Método especial que se llama cuando se hace print def __str__(self):)

        return «Estrella {}».format(self.name)

La clase tiene una función principal especial __init__() que construye el elemento de la clase Star (llamado objeto) y que se ejecuta cuando crea un nuevo objeto o instancia de esa clase; hemos puesto name como parámetro único obligatorio. La variable especial self con la que empieza cada función (llamadas métodos en la POO), se refiere al objeto en concreto que estamos creando, esto se verá más claro con un ejemplo. Ahora ya podemos crear objetos tipo Star:

   # Importante

        Librería star.py que incluye la clase Star import stars

        Instancia (objeto) nueva de Star, con un parámetro (el nombre), obligatorio estrella1 = stars.Star(«Altair»)

        Lo que devuelve al imprimir el objeto, según el método __str__ print(estrella1) # Estrella Altair



***
#  Programas realizados en PyCharm Community Edition 2021.2.2

    class Profesor:
        nombre= ""
        materia= ""
        estudiantes = 0

    def _init_(self, nombre, materia, estudiantes):
        self.nombre = nombre
        self.materia = materia
        self.estudiantes = estudiantes

    class Estudiante:

    nombre = ""
    grado = ""
    deberes = ""
    profesor = Profesor

    def _init_(self, name, grado, deberes, profesor):
        self.nombre = name
        self.grado = grado
        self.deberes = deberes
        self.profesor = profesor.nombre

        P1 = Profesor("Francisco Muñoz", "Sociales", 34)
        E1 = Estudiante("Josué Piedra ÑAÑITO ", "1 Bachillerato", 3, P1)

        print("\n")
        print("El nombre del estudiante es " + E1.nombre + ". Se encuentra en el grado: " + E1.grado + ".")
        print("Su profesor es: " + E1.profesor)
        print("La materia que imparte es "+ P1.materia)


***
        class Programador:
        nombre = ""
        lenguajeProgramacion = ''
        sueldo = 0.0
        horasTrabajadas = 0
        precioHoras = 0.0

        def __init__(self, n, e, s):
           self.nombre = n
           self.precioHoras = e
           self.horasTrabajadas = s
           self.sueldo = self.calcularSueldo()

        def calcularSueldo (self):
           self.sueldo = self.precioHoras * self.horasTrabajadas
        return self.sueldo

        objeto1 = Programador('Camilo', 3.5, 40)
        print(objeto1.sueldo)



***


    class Llanta:
       Precio = 0.0
       Color = ""
       def init(self, precio, color):
       self.Precio = precio
       self.Color = color

       class Color:
           color = " "
           precio = 0.0
           def init(self, color, precio):
           self.color = color
           self.precio = precio

       class Espesjos:
            Tipo = " "
            Precio = " "
            Automaticos = False;
            def init(self, tipo, precio, automaticos):
            self.Tipo = tipo
            self.Precio = precio
            self.Automaticos = automaticos
 
       class Carro:
            Color = Color
            llanta = Llanta
            Espejos = Espesjos
            PrecioBase = 0.0
              def init(self, color, Llanta, Espejos):
              self.color = color.color
              self.llanta = Llanta;
              self.Espejos = Espejos;

           def calcularPrecio(self):
              self.PrecioBase = self.color.precio + self.llanta.Precio + self.PrecioBase + self.Espejos.precio;

           class Cliente:
               Nombre = ""
               Cédula = " "
               Carro = Carro
               def init(self, nombre, cedula, carro):
               self.Nombre = nombre
               self.Cédula = cedula
               self.Carro = carro

          e1 = Espesjos("R13", 324.5, True)
          l1 = Llanta(200.4,"negras")
          c1 = Color("Rojo Mate", 23.4)
          C1 = Carro(c1, l1, e1)
          Cliente1 = Cliente("Isaac Jimenes", "110535305", C1)