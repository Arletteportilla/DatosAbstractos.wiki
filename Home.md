# Datos Abstractos
# Introducción:
Los datos abstractos son estructuras fundamentales en la programación y la informática que permiten organizar y manipular datos de manera eficiente. Proporcionan una abstracción de los datos subyacentes y definen un conjunto de operaciones para interactuar con ellos. Los datos abstractos son una parte esencial en la resolución de problemas y se utilizan en una amplia variedad de aplicaciones y algoritmos.

# Contenido:

### Definición de Datos Abstractos: Aquí puedes explicar en qué consisten los datos abstractos y cómo se utilizan para encapsular datos y operaciones relacionadas en una estructura cohesiva.

###  Tipos de Datos Abstractos: Puedes enumerar y describir algunos de los tipos de datos abstractos más comunes, como pilas (stacks), colas (queues), listas enlazadas (linked lists), árboles (trees), grafos (graphs), conjuntos (sets), entre otros. Explica brevemente cómo funcionan y en qué situaciones se utilizan.

### Implementación de Datos Abstractos: Puedes mencionar que los datos abstractos se pueden implementar en diferentes lenguajes de programación utilizando estructuras de datos y algoritmos específicos. A continuación, puedes proporcionar ejemplos de código en lenguajes populares como Python, C++ o Java para mostrar cómo se pueden implementar algunos de los datos abstractos mencionados anteriormente.
# Pila 
### class Stack:
###     def __init__(self):
###         self.items = []

###     def is_empty(self):
###         return len(self.items) == 0

###     def push(self, item):
###         self.items.append(item)

###     def pop(self):
###         if not self.is_empty():
###             return self.items.pop()
###         return None

###     def peek(self):
###         if not self.is_empty():
###             return self.items[-1]
###         return None

###     def size(self):
###         return len(self.items)
# colas
### class Queue:
###     def __init__(self):
###         self.items = []

###     def is_empty(self):
###         return len(self.items) == 0

###     def enqueue(self, item):
###         self.items.append(item)

###     def dequeue(self):
###         if not self.is_empty():
###             return self.items.pop(0)
###         return None

###     def peek(self):
###         if not self.is_empty():
###             return self.items[0]
###         return None

###     def size(self):
###         return len(self.items)
# lista enlazada
### class Node:
###     def __init__(self, data):
###         self.data = data
###         self.next = None

### class LinkedList:
###     def __init__(self):
###         self.head = None

###     def is_empty(self):
###         return self.head is None

###     def insert_at_head(self, data):
###         new_node = Node(data)
###         new_node.next = self.head
###         self.head = new_node

###     def insert_at_tail(self, data):
###         new_node = Node(data)
###         if self.is_empty():
###             self.head = new_node
###         else:
###             current = self.head
###             while current.next is not None:
###                 current = current.next
###             current.next = new_node

###     def search(self, data):
###         current = self.head
###         while current is not None:
###             if current.data == data:
###                 return True
###             current = current.next
###         return False

###     def delete(self, data):
###         if self.is_empty():
###             return
###         if self.head.data == data:
###             self.head = self.head.next
###             return
###         current = self.head
###         while current.next is not None:
###             if current.next.data == data:
###                 current.next = current.next.next
###                 return
###             current = current.next

###     def display(self):
###         current = self.head
###         while current is not None:
###             print(current.data, end=" ")
###             current = current.next
###         print()

### linked_list = LinkedList()

### linked_list.insert_at_head(10)
### linked_list.insert_at_head(20)
### linked_list.insert_at_tail(30)
### linked_list.insert_at_tail(40)

### linked_list.display()  

### print("¿Está el elemento 30 en la lista?", linked_list.search(30))  # Salida: True
### print("¿Está el elemento 50 en la lista?", linked_list.search(50))  # Salida: False

### linked_list.delete(30)
### linked_list.display()  

# Arboles
### class Node:
###     def __init__(self, data):
###         self.data = data
###         self.left = None
###         self.right = None

### class BinaryTree:
###     def __init__(self):
###         self.root = None

###     def insert(self, data):
###         if self.root is None:
###             self.root = Node(data)
###         else:
###             self._insert_recursive(data, self.root)

###     def _insert_recursive(self, data, node):
###         if data < node.data:
###             if node.left is None:
###                 node.left = Node(data)
###             else:
###                 self._insert_recursive(data, node.left)
###         elif data > node.data:
###             if node.right is None:
###                 node.right = Node(data)
###             else:
###                 self._insert_recursive(data, node.right)

###     def search(self, data):
###         return self._search_recursive(data, self.root)

###     def _search_recursive(self, data, node):
###         if node is None or node.data == data:
###             return node is not None
###         elif data < node.data:
###             return self._search_recursive(data, node.left)
###         else:
###             return self._search_recursive(data, node.right)

###     def display(self):
###         self._display_recursive(self.root)

###     def _display_recursive(self, node):
###         if node is not None:
###             self._display_recursive(node.left)
###             print(node.data, end=" ")
###             self._display_recursive(node.right)
### binary_tree = BinaryTree()

### binary_tree.insert(50)
### binary_tree.insert(30)
### binary_tree.insert(70)
### binary_tree.insert(20)
### binary_tree.insert(40)
### binary_tree.insert(60)
### binary_tree.insert(80)

### binary_tree.display()  

### print("¿Está el elemento 40 en el árbol?", binary_tree.search(40)) 
### print("¿Está el elemento 90 en el árbol?", binary_tree.search(90))  

