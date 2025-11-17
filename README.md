# Category Module — CRUD, Pagination, and Performance
Designed and developed a new Category module with complete CRUD functionality.
Resolved existing code defects and enhanced the overall performance of the module.
Implemented pagination in the Category module to optimize data retrieval and display.
Utilized Servlet and JSP for backend processing and dynamic web page creation.
Integrated the application with a MySQL database to manage product category information efficiently.
Technologies Used: Java, Servlet, JSP, MySQL.

GitHub: https://github.com/VishwaKumar07

A simple e‑commerce web application built with Java (JSP, Servlets, JSTL), Maven, and MySQL. It demonstrates common storefront features such as product browsing, cart, checkout, order history, and basic admin/product management.

## Features
- Shop browsing with categories and product detail pages
- Shopping cart and checkout flow
- User registration, login, and profile management
- Order history and order detail pages
- Seller/admin product and order management
- Responsive UI built with JSP templates and static assets

## Tech Stack
- Java 8+, JSP, Servlets, JSTL
- MySQL (Connector/J 5.1.x)
- Maven (WAR packaging)
- Apache Tomcat 9+ (or any compatible servlet container)

## Prerequisites
- `JDK 8+`
- `Apache Maven 3.6+`
- `MySQL 5.7+ or 8.0`
- `Apache Tomcat 9+`

## Project Structure
- `pom.xml` – Maven configuration
- `src/main/java/` – Application source code
  - `com.ecommerce.control` – Servlet controllers
  - `com.ecommerce.dao` – Data access objects (DAOs)
  - `com.ecommerce.entity` – Domain entities
  - `com.ecommerce.database` – Database connection helper
- `src/main/webapp/` – JSP pages, templates, static assets
  - `index.jsp`, `shop.jsp`, `cart.jsp`, `checkout.jsp`, `login.jsp`, `register.jsp`, `order-history.jsp`, `order-detail.jsp`, `product-management.jsp`, `order-management.jsp`, `profile-page.jsp`, etc.
  - `templates/` – Shared `head.jsp`, `header.jsp`, footers
  - `static/` – CSS, JS, images
- `screenshots/` – UI previews
- `myecommerce.sql`, `Dump20210903.sql` – Database schema/data dumps

## Database Setup
- Create a database (e.g., `myecommerce`) in MySQL.
- Import the included SQL dump:
  - Option A (Workbench): open `myecommerce.sql` and run.
  - Option B (CLI): `mysql -u <user> -p <db_name> < myecommerce.sql`
- Configure credentials in the code:
  - Edit `src/main/java/com/ecommerce/database/Database.java` and set your own `jdbc:mysql://<host>:<port>/<db>`, username, and password.
  - The project currently uses:
    - URL: `jdbc:mysql://localhost:3306/myecommerce`
    - User: `root`
    - Password: `admin`
  - If you use MySQL 8.x, consider upgrading the driver and URL:
    - Maven dependency: `mysql:mysql-connector-j` `8.x`
    - Driver: `com.mysql.cj.jdbc.Driver`
    - URL example: `jdbc:mysql://localhost:3306/myecommerce?useSSL=false&serverTimezone=UTC`

## Build
- Run `mvn clean package` to build the WAR.
- Output: `target/myecommerce-1.0-SNAPSHOT.war`

## Run (Tomcat)
- Copy the WAR to Tomcat `webapps/` (rename to `myecommerce.war` if you want a cleaner context path).
- Start Tomcat.
- Open `http://localhost:8080/myecommerce/` (or `http://localhost:8080/` if renamed).

## Tests
- Run unit tests: `mvn test`

## Configuration Notes
- JDBC connection is centralized in `Database.java`. Most DAOs call `new Database().getConnection()`.
- If you prefer externalized configuration, you can refactor to load DB properties from a file (e.g., `src/main/resources/db.properties`) and keep credentials out of source.
- This project uses legacy Connector/J 5.x APIs (`com.mysql.jdbc.Driver`). Upgrading to 8.x is recommended.

## Screenshots
- Home
  - ![Home](screenshots/home.png)
- Shop
  - ![Shop](screenshots/shop.png)
- Cart
  - ![Cart](screenshots/cart.png)
- Checkout
  - ![Checkout](screenshots/checkout.png)
- Login / Register
  - ![Login](screenshots/login.png)
  - ![Register](screenshots/register.png)
- Product Management
  - ![Product Management](screenshots/manage_seller_products.png)
- Orders History
  - ![Orders History](screenshots/orders_history.png)

## Common Issues
- Blank pages or `HTTP 500`: check Tomcat logs; ensure DB credentials are correct in `Database.java`.
- `ClassNotFoundException com.mysql.jdbc.Driver`: ensure the MySQL connector dependency is present and Tomcat can load it via the WAR.
- `Communications link failure`: verify MySQL host/port and that the DB is listening; check firewall.

## Contributing
- Fork the repo, create a feature branch, and open a pull request.
- Please include clear descriptions and any relevant screenshots.

## Author
- GitHub: https://github.com/VishwaKumar07

## License
- No explicit license is provided. Treat this as a learning/demo project.