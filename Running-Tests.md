To ensure the reliability and correctness of your application, it's essential to execute tests. Follow these simple steps:

1. **Create a Separate Test Database:**

    Start by creating a dedicated test database for your application. You can name it `ims-admin-testing` to keep it distinct from your production database.

2. **Run Tests:**

    You have two convenient options for running tests:

    - **Using Pest:**

        Execute tests with Pest, a delightful PHP testing framework. Simply run the following command:

        ```bash
        ./vendor/bin/pest
        ```

    - **Using Artisan:**

        Laravel's Artisan command-line tool provides seamless testing capabilities. Run the tests with the following Artisan command:

        ```bash
        php artisan test
        ```


Running tests is crucial to ensure the reliability and correctness of your application's functionality. The above command will initiate the testing process and provide you with valuable insights into the quality of your codebase.