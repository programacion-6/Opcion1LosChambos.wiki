Los patrones de diseño que se utilizaron en el desarrollo del proyecto son los siguientes:
### STRATEGY

Se utilizó el patrón Strategy para manejar operaciones de búsqueda con criterios específicos.

- **Interfaz ISearchCriteria**: Define el método `matches(item: T): boolean`, implementado por todas las clases concretas de criterios de búsqueda. Esto proporciona un contrato común para evaluar si un elemento cumple con ciertos criterios.

#### Clases Concretas de Criterios de Búsqueda:

- **Libros**:
  - **TitleSearchCriteria**: Busca libros por título.
  - **AuthorSearchCriteria**: Busca libros por autor.
  - **ISBNSearchCriteria**: Busca libros por ISBN.

- **Patrones**:
  - **NameSearchCriteria**: Busca patrones por nombre.
  - **MembershipNumberSearchCriteria**: Busca patrones por número de membresía.

- **Transacciones de Préstamo**:
  - **OverDueBooksSearchCriteria**: Identifica transacciones de libros vencidos.
  - **CurrentlyBorrowedBooksSearchCriteria**: Encuentra libros actualmente prestados.
  - **PatronBorrowingHistorySearchCriteria**: Busca el historial de préstamos de un patrón específico.

El patrón Strategy permite búsquedas flexibles y extendibles, facilitando la adición de nuevos criterios simplemente implementando `ISearchCriteria`.
![image](https://github.com/user-attachments/assets/4c6ab005-5bb2-4cf7-af5b-5af43f67bfba)

---

### TEMPLATE METHOD

El patrón Template Method se aplicó para estructurar tanto la validación de datos como la gestión de entidades en el sistema:

#### Validación de datos:

- **Clase Abstracta Validator**: Define una estructura base para validadores, incluyendo un diccionario privado `Validations` que almacena las validaciones específicas para cada tipo de objeto.

##### Clases Concretas de Validación:

- **BookValidator**: Valida libros, verificando que el ISBN sea válido o que el título no esté vacío.
- **PatronValidator**: Valida patrones, asegurando que el nombre no esté vacío y que el número de membresía sea válido.
- **BorrowingTransactionValidator**: Valida transacciones de préstamo.
- **ReservationValidator**: Valida reservas de libros.
- **FineValidator**: Valida multas, asegurando que el monto sea positivo.

Este enfoque permite una lógica de validación reutilizable y extensible, donde la clase base `Validator` maneja la estructura general y las clases concretas definen las reglas específicas.
![image](https://github.com/user-attachments/assets/2baf2991-7b6a-4e18-8e9d-ef32fb9d50b8)

#### Gestión de Entidades

Se implementó Template Method para gestionar la adición, actualización, eliminación y búsqueda de entidades.

- **Clase Abstracta AManager**: Gestiona una colección de elementos de tipo `T`, con métodos para añadir (`add`), actualizar (`update`), eliminar (`remove`), y buscar (`search`) elementos.

##### Clases Concretas de Gestión:

- **BookManager**: Gestiona libros, permitiendo actualizar la información de un libro.
- **PatronManager**: Gestiona patrones, permitiendo la actualización de la información de un patrón.
- **BorrowingTransactionsManager**: Gestiona transacciones de préstamo.
- **ReservationManager**: Gestiona reservas de libros.
- **FineManager**: Gestiona multas, incluyendo métodos adicionales como `payFine()` y `calculateFine()`.

Este patrón permite compartir la lógica básica de gestión entre todos los tipos de entidades, mientras que las clases derivadas personalizan la lógica según las necesidades específicas de cada entidad.
![image](https://github.com/user-attachments/assets/de1e5c02-d687-46a2-bfe4-2632bca78a30)

---

### ENTITY

Se utilizó el patrón Entity para estructurar los objetos fundamentales del sistema.

- **Interfaz IEntity**: Proporciona un identificador único `Id` de tipo `Guid` para todas las entidades, asegurando su unicidad.

#### Clases Concretas:

- **Book**: Representa un libro con propiedades como `title`, `author`, `ISBN`.
- **Patron**: Representa un miembro de la biblioteca, con métodos como `borrowBook()` y `returnBook()`.
- **BorrowingTransaction**: Gestiona el ciclo de vida de un préstamo de libro, incluyendo métodos como `borrowBook()` y `returnBook()`.
- **Fine**: Representa una multa, con métodos como `payFine()`.
- **Reservation**: Gestiona reservas de libros, incluyendo métodos como `isAvailable()` y `cancel()`.

Este enfoque asegura que cada objeto clave del sistema esté bien definido y encapsule tanto los datos como el comportamiento relevante.
![image](https://github.com/user-attachments/assets/6cb04dda-8c6c-403c-8134-42d1e2d694f4)

---

### COMMAND

Se implementó el patrón de diseño Command para encapsular las acciones de la interfaz de usuario (UI) en objetos de comando independientes que pueden ejecutarse uniformemente.

- **Interfaz ICommand**: Define el método `execute()`, proporcionando un contrato común para todas las operaciones de la UI.

#### Clases de Comando Concretas:

- **SearchEntityByIdCommand<T>**: Busca entidades por ID utilizando un administrador de entidades.
- **AddBookCommand**, **DeleteBookCommand**, **UpdateBookCommand**: Encapsulan las operaciones de agregar, eliminar y actualizar libros en la biblioteca.
- **SearchBookByAuthorCommand**, **SearchBookByISBNCommand**, **SearchBookByTitleCommand**: Encapsulan la lógica de búsqueda de libros por autor, ISBN y título, respectivamente.
- **AddPatronCommand**, **DeletePatronCommand**, **UpdatePatronCommand**: Manejan la adición, eliminación y actualización de usuarios en la biblioteca.
- **BorrowBookCommand**, **ReturnBookCommand**: Gestionan el préstamo y devolución de libros.
- **SearchBorrowedTransactionsHistoryCommand**, **SearchCurrentlyBorrowedTransactionsCommand**, **SearchOverdueBorrowedTransactionsCommand**: Encapsulan la lógica para buscar transacciones de préstamo históricas, activas y vencidas.
![image](https://github.com/user-attachments/assets/7df97432-075d-4813-bc9e-6369cf713b86)
