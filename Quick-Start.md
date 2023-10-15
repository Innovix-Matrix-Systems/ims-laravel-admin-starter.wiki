
1. **Choose Your Local Development Tool:**

   Select your preferred local development tool, such as [Laragon](https://github.com/leokhoa/laragon), XAMPP, WAMP, or any other tool that suits your needs.

   ### Version Requirments ###
   - Node 16+
   - PHP version 8.1+
   - MYSQL version 8.0+


2. **Configure Your Environment:**

   Update your `.env` file with the correct database credentials.

3. **Install Dependencies:**

    Run the following command to install required dependencies using npm and build them:

    ```bash
    npm install
    npm run build
    ```

   Run the following command to install the required dependencies using Composer:

   ```bash
   composer install
   ```
4. **Migrate and Seed the Database:**
    Initialize and seed the database with default data using:
    ```bash 
    php artisan migrate --seed
    ```

    Now, your project is ready for use. You can access the admin panel via the provided route. If you've run the seed command, log in with the provided credentials. Customize and expand your application as needed.