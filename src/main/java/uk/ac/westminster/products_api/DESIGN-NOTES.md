# Tutorial 7 – Design notes

(a) Modularity: I separated storage from business rules: ProductService.java now only holds rules such as the not-found check, and all storage sits behind the ProductRepository interface in repository/ProductRepository.java.

(b) Testability: Because ProductController and ProductService now receive their dependencies through constructors, a test can create ProductService with new and give it a fake ProductRepository, which was impossible when the list was built inside the service in Lecture 6.

(c) Swap test: If I moved to a database I would only write a new class that implements ProductRepository; ProductService and ProductController would not change at all, because they only depend on the interface.