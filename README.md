# Hash tables
An object-oriented implementation of hash tables in Python that demonstrates three collision resolution techniques, automatic resizing, and rehashing.

Developed for CSC 365 at Louisiana Tech University.

## Collision Resolution Techniques
- **Linear Probing:** Sequentially searches for the next available bucket when a collision occurs.
- **Quadratic Probing:** Uses squared offsets to search for an available bucket.
- **Separate Chaining:** Stores colliding values in linked lists within each bucket.

## Features
- Configurable initial table capacity
- Modulo-based hash function
- Automatic resizing at a 75% load factor threshold
- Rehashing of existing values upon resizing
- Individual and bulk integer insertion
- Console visualization of table structures

## Implementation
The program uses an abstract base class to define shared hash table functionality. Each collision resolution techniques is implemented through a separate subclass.

| Class | Purpose |  
| --- | --- |
| `Node` | Stores values and node references |
| `Table` | Abstract hash table base class |
| `LinearTable` | Linear probing |
| `QuadTable` | Quadratic probing |
| `ChainingTable` | Separate chaining |

## Usage
Requires Python 3. No external dependencies.

```bash
python hashtable.py
```

The program demonstrates each collision resolution technique using the same set of integer values.

## Technologies and Concepts
- Python
- Data structures and algorithms
- Object-oriented programming
- Abstraction and inheritance
- Linked lists
- Hashing
