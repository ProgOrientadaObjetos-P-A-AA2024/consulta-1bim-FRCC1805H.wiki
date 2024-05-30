# Consulta de Constructores de Python 
La función de los constructores es asignar valores a los elementos de clase cuando se crea un objeto de esa misma clase.
El constructor es un método especial que se llama automáticamente cuando se crea un objeto de una clase. En PHP, el constructor se define con el nombre “__construct”.
La función de los constructores es asignar valores a los elementos de clase cuando se crea un objeto de esa misma clase. Cuando un objeto se crea en Python, se inicializa el python constructor con la siguiente instrucción: def _ _ init_ _ (self).

## Constructor de una clase con Python
A continuación se presenta una clase con propiedades, un constructor y una función. El ejemplo es suficiente para ilustrar los constructores
class Mascota():
    nombre = ""
    edad = 0

    def __init__(self, nombre, edad):
        self.nombre = nombre
        self.edad = edad
        # Aquí pueden ir más cosas que se hacen en un constructor

    def saludar(self):
        print("¡Hola! Me llamo {} y mi edad es {}".format(
            self.nombre, self.edad))


mascota = Mascota("Maggie", 3)
mascota.saludar()
otra_mascota = Mascota("Snowball", 1)
otra_mascota.saludar()

## Métodos de instancia

Un método de instancia es un método que modifica o accede al estado del objeto al que hace referencia. Recibe self como primer parámetro, el cual se convierte en el propio objeto sobre el que estamos trabajando. Python envía este argumento de forma transparente: no hay que pasarlo como argumento.

Veamos un ejemplo en el que, además del constructor, creamos un método de instancia para hacer que un droide se mueva:

class Droid:
def __init__(self, name: str):  # método de instancia -> constructor
        self.name = name
        self.covered_distance = 0
def move_up(self, steps: int) -> None:  # método de instancia
        self.covered_distance += steps
        print(f'Moving {steps} steps')
droid = Droid('C1-10P')
droid.move_up(10)

## Métodos de clase

Un método de clase es un método que modifica o accede al estado de la clase a la que hace referencia. Recibe cls como primer parámetro, el cual se convierte en la propia clase sobre la que estamos trabajando. Python envía este argumento de forma transparente. La identificación de estos métodos se completa aplicando el decorador @classmethod a la función.

Veamos un ejemplo en el que implementamos un método de clase que muestra el número de droides creados:

class Droid:
    count = 0

    def __init__(self):
        Droid.count += 1
@classmethod
    def total_droids(cls) -> None:
        print(f'{cls.count} droids built so far!')
droid1 = Droid()
droid2 = Droid()
droid3 = Droid()
Droid.total_droids()

## Métodos estáticos

Un método estático es un método que no «debería» modificar el estado del objeto ni de la clase. No recibe ningún parámetro especial. La identificación de estos métodos se completa aplicando el decorador @staticmethod a la función.

Veamos un ejemplo en el que creamos un método estático para devolver las categorías de droides que existen en StarWars:

class Droid:
    def __init__(self):
        pass
@staticmethod
    def get_droids_categories() -> tuple[str]:
        return ('Messeger', 'Astromech', 'Power', 'Protocol')
Droid.get_droids_categories()

## MÉTODOS DECORADOS

Es posible que, según el escenario, queramos decorar ciertos métodos de nuestra clase. Esto lo conseguiremos siguiendo la misma estructura de [decoradores](https://aprendepython.es/core/modularity/functions/#decoradores) que ya hemos visto, pero con ciertos matices.

A continuación veremos un ejemplo en el que creamos un decorador para auditar las acciones de un droide y saber quién ha hecho qué:
lass Droid:
    @staticmethod
    def audit(method):
        def wrapper(self, *args, **kwargs):
            print(f'Droid {self.name} running {method.__name__}')
            return method(self, *args, **kwargs)  # Ojo llamada!
        return wrapper
def __init__(self, name: str):
        self.name = name
        self.pos = [0, 0]
 @audit
    def move(self, x: int, y: int):
        self.pos[0] += x
        self.pos[1] += y
 @audit
    def reset(self):
        self.pos = [0, 0]
droid = Droid('B1')
droid.move(1, 1)
droid.reset()

A tener en cuenta la llamada al método de instancia dentro del decorador:

method(self, *args, **kwargs) == self.method(*args, **kwargs)

El decorador se puede poner dentro o fuera de la clase. Por una cuestión de encapsulamiento podría tener sentido dejarlo dentro de la clase como método estático.

## Métodos mágicos

Cuando escribimos 'hello world' * 3 ¿cómo sabe el objeto 'hello world' lo que debe hacer para multiplicarse con el objeto entero 3? O dicho de otra forma, ¿cuál es la implementación del operador * para «strings» e «int»? En valores numéricos puede parecer evidente (siguiendo los operadores matemáticos), pero no es así para otros objetos. La solución que proporciona Python para estas (y otras) situaciones son los métodos mágicos.

Los métodos mágicos empiezan y terminan por doble subguión __ (es por ello que también se les conoce como «dunder-methods»). Uno de los «dunder-methods» más famosos es el constructor de una clase: __init__().

Para el caso de los operadores, existe un método mágico asociado (que podemos personalizar). Por ejemplo la comparación de dos objetos se realiza con el método __eq__():

![magic-methods](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-FRCC1805H/assets/147664269/b80910d7-24c1-42c0-a9b8-53c4bc597771)

Equivalencia entre operador y método mágico

Extrapolando esta idea a nuestro universo StarWars, podríamos establecer que dos droides son iguales si su nombre es igual, independientemente de que tengan distintos números de serie:

class Droid:
    def __init__(self, name: str, serial_number: int):
        self.name = name
        self.serial_number = serial_number
def __eq__(self, droid: Droid) -> bool:
return self.name == droid.name
droid1 = Droid('C-3PO', 43974973242)
droid2 = Droid('C-3PO', 85094905984)
droid1 == droid2  # llamada implícita a __eq__
True
droid1.__eq__(droid2)
True
![magic-methods-list](https://github.com/ProgOrientadaObjetos-P-A-AA202
![magic-methods-list](https://github.com/ProgOrientadaObjetos-P-A-AA2024/consulta-1bim-FRCC1805H/assets/147664269/c45b6d28-df0b-4335-8e5d-32c11efb9f01)
4/consulta-1bim-FRCC1805H/assets/147664269/5f34f803-17b2-438c-8684-6b50796e7d0d)
