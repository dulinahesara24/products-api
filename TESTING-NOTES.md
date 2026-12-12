# Tutorial 8 – Testing notes

(a) DigitalProductTest checks the price rule (setPrice rejects negative values) and the discount rule at both boundaries (0 and 0.20) and just outside them (-0.01 and 0.21); ProductServiceTest checks getAllProducts, getProductById, addProduct and deleteProduct on both their found and not-found paths; InMemoryProductRepositoryTest checks save, findById and delete on the real repository. Two tests found real bugs: setPrice accepted negative prices and DigitalProduct.applyDiscount accepted any rate, so I added both checks.

(b) In ProductServiceTest the ProductRepository is a Mockito mock, so when a test fails the problem is in ProductService's own logic, not in storage.

(c) The coverage report showed ProductService at __% line coverage; getAllSummaries and findByName are not tested yet, and ProductController and GlobalExceptionHandler have no tests because I did not do the optional @WebMvcTest.