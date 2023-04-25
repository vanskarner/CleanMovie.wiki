These are the classic characteristics that have been presented to us since 2012 with the description of [Clean Architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html):

* :white_check_mark: **Independent of Frameworks**: The architecture should not depend on frameworks, they are just tools.
* :white_check_mark: **Testable**: The business rules can be tested in isolation.
* :white_check_mark: **Independent of UI**: Changes in the user interface do not affect the other layers.
* :white_check_mark: **Independent of Database**: The database does not affect the development of the other layers
* :white_check_mark: **Independent of any external agency**: The business rules are ignorant of the other layers

After reading the book, I humbly consider that the following characteristics should be added:

* :white_check_mark: **Scalable**: Ease of adding new features.
* :white_check_mark: **Reveals its purpose**: The structure of the top level reveals its workings to developers.
* :white_check_mark: **Modular encapsulation or strict encapsulation**: Shows only what is necessary.
* :white_check_mark: **Independent development capability**: The system architecture will support team organization.

Personally, I believe that all of these characteristics represent Modern Clean Architecture.

Feel free to discuss these points in the [Discussion Section](https://github.com/vanskarner/CleanMovie/discussions)