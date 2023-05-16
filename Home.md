# Datos Abstractos
# Introducción:
Los datos abstractos son estructuras fundamentales en la programación y la informática que permiten organizar y manipular datos de manera eficiente. Proporcionan una abstracción de los datos subyacentes y definen un conjunto de operaciones para interactuar con ellos. Los datos abstractos son una parte esencial en la resolución de problemas y se utilizan en una amplia variedad de aplicaciones y algoritmos.

# Contenido:

## Definición de Datos Abstractos: Aquí puedes explicar en qué consisten los datos abstractos y cómo se utilizan para encapsular datos y operaciones relacionadas en una estructura cohesiva.

## Tipos de Datos Abstractos: Puedes enumerar y describir algunos de los tipos de datos abstractos más comunes, como pilas (stacks), colas (queues), listas enlazadas (linked lists), árboles (trees), grafos (graphs), conjuntos (sets), entre otros. Explica brevemente cómo funcionan y en qué situaciones se utilizan.

## Implementación de Datos Abstractos: Puedes mencionar que los datos abstractos se pueden implementar en diferentes lenguajes de programación utilizando estructuras de datos y algoritmos específicos. A continuación, puedes proporcionar ejemplos de código en lenguajes populares como Python, C++ o Java para mostrar cómo se pueden implementar algunos de los datos abstractos mencionados anteriormente.
# Pila 
class Stack:
    def __init__(self):
        self.items = []

    def is_empty(self):
        return len(self.items) == 0

    def push(self, item):
        self.items.append(item)

    def pop(self):
        if not self.is_empty():
            return self.items.pop()
        return None

    def peek(self):
        if not self.is_empty():
            return self.items[-1]
        return None

    def size(self):
        return len(self.items)
