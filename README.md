# PetHub 🐾

**A Full-Featured Pet Store Web Application**

---

## Overview

PetHub is a complete pet store web application built using **Java Servlets & JSP** with the **MVC (Model-View-Controller)** architectural pattern. It provides a comprehensive platform for users to browse pets, manage shopping carts, and place orders, with an admin dashboard for inventory and order management.

---

## ✨ Key Features

✅ **User Authentication** - Secure login and registration system  
✅ **Product Browsing** - Browse available pets with detailed information  
✅ **Shopping Cart** - Add/remove items from cart with quantity management  
✅ **Order Management** - Complete order placement and tracking system  
✅ **Admin Dashboard** - Manage inventory, orders, and categories  
✅ **Payment Integration** - Secure checkout process  
✅ **Responsive Design** - Clean and user-friendly interface  
✅ **Database Persistence** - MySQL with JDBC connectivity  

---

## 🛠 Tech Stack

**Frontend:**
- JSP (JavaServer Pages)
- HTML5
- CSS3
- JavaScript

**Backend:**
- Java Servlets
- JSP
- JDBC (Java Database Connectivity)
- MVC Architecture

**Database:**
- MySQL 8.0+

**Server:**
- Apache Tomcat 9.0+ (Recommended)

**Tools:**
- Apache Maven for build management
- Postman for API/form testing
- MySQL Workbench for database management

---

## 📋 Core Modules

### 1. **Authentication Module**
- User registration and login
- Password validation and security
- Session management

### 2. **Product Management**
- Browse all available pets
- Filter by category
- View detailed product information
- Stock availability tracking

### 3. **Shopping Cart**
- Add/remove items to cart
- Update quantities
- Calculate total price
- Session-based cart persistence

### 4. **Order Module**
- Place new orders
- View order history
- Track order status
- Generate order receipts

### 5. **Admin Module** (Admin Only)
- Manage pet inventory
- Add/edit/delete products
- View all orders
- Manage order status
- Category management

---

## 🚀 Getting Started

### Prerequisites
- Java 8+ (JDK 8 or higher)
- Apache Tomcat 9.0+
- MySQL 8.0+
- Maven 3.6+

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Kishore-Reddy47/PetHub.git
   cd PetHub
   ```

2. **Create MySQL database**
   ```sql
   CREATE DATABASE pethub_db;
   USE pethub_db;
   ```

3. **Import database schema**
   ```bash
   # Execute the provided SQL script
   mysql -u root -p pethub_db < db/pethub_schema.sql
   ```

4. **Configure database connection**
   
   Edit `src/main/resources/db.properties`:
   ```properties
   db.url=jdbc:mysql://localhost:3306/pethub_db
   db.username=root
   db.password=your_password
   db.driver=com.mysql.cj.jdbc.Driver
   ```

5. **Build the project**
   ```bash
   mvn clean install
   ```

6. **Deploy to Tomcat**
   - Copy the WAR file to `$TOMCAT_HOME/webapps/`
   - Start Tomcat server
   - Access the application at `http://localhost:8080/PetHub`

---

## 📚 Database Schema

### Users Table
```sql
CREATE TABLE users (
    user_id INT PRIMARY KEY AUTO_INCREMENT,
    username VARCHAR(50) UNIQUE NOT NULL,
    email VARCHAR(100) UNIQUE NOT NULL,
    password VARCHAR(255) NOT NULL,
    full_name VARCHAR(100),
    phone VARCHAR(20),
    address TEXT,
    role ENUM('USER', 'ADMIN') DEFAULT 'USER',
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP ON UPDATE CURRENT_TIMESTAMP
);
```

### Products Table
```sql
CREATE TABLE products (
    product_id INT PRIMARY KEY AUTO_INCREMENT,
    product_name VARCHAR(100) NOT NULL,
    category_id INT,
    description TEXT,
    price DECIMAL(10, 2) NOT NULL,
    stock_quantity INT DEFAULT 0,
    image_url VARCHAR(255),
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (category_id) REFERENCES categories(category_id)
);
```

### Categories Table
```sql
CREATE TABLE categories (
    category_id INT PRIMARY KEY AUTO_INCREMENT,
    category_name VARCHAR(50) UNIQUE NOT NULL,
    description TEXT
);
```

### Orders Table
```sql
CREATE TABLE orders (
    order_id INT PRIMARY KEY AUTO_INCREMENT,
    user_id INT NOT NULL,
    order_date TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    total_amount DECIMAL(10, 2),
    status ENUM('PENDING', 'CONFIRMED', 'SHIPPED', 'DELIVERED', 'CANCELLED') DEFAULT 'PENDING',
    FOREIGN KEY (user_id) REFERENCES users(user_id)
);
```

### Order Items Table
```sql
CREATE TABLE order_items (
    order_item_id INT PRIMARY KEY AUTO_INCREMENT,
    order_id INT NOT NULL,
    product_id INT NOT NULL,
    quantity INT NOT NULL,
    price DECIMAL(10, 2),
    FOREIGN KEY (order_id) REFERENCES orders(order_id),
    FOREIGN KEY (product_id) REFERENCES products(product_id)
);
```

---

## 📁 Project Structure

```
PetHub/
├── src/
│   ├── main/
│   │   ├── java/
│   │   │   ├── com/pethub/
│   │   │   │   ├── controller/   # Servlets
│   │   │   │   ├── model/        # JavaBeans/POJOs
│   │   │   │   ├── dao/          # Data Access Objects
⌂   │   │   │   ├── util/         # Utility classes
│   │   │   │   └── filter/       # Authentication filters
│   │   ├── webapp/
│   │   │   ├── WEB-INF/
│   │   │   │   ├── web.xml      # Deployment descriptor
│   │   │   │   └── jsp/         # JSP pages
│   │   │   ├── css/         # Stylesheets
│   │   │   ├── js/          # JavaScript files
│   │   │   └── images/      # Image assets
│   │   └── resources/
⌂   │   │   └── db.properties
│   ├── test/                 # Unit tests
│   ├── pom.xml               # Maven configuration
└── db/
    └── pethub_schema.sql     # Database schema
```

---

## 📄 User Workflows

### Customer Workflow
1. Register/Login to the system
2. Browse available pets by category
3. View pet details and specifications
4. Add pets to shopping cart
5. Proceed to checkout
6. Place order and confirm payment
7. View order history and status

### Admin Workflow
1. Login with admin credentials
2. Access admin dashboard
3. Manage product inventory
4. View and process orders
5. Manage categories
6. Generate reports

---

## 🔐 Security Features

- Password hashing for secure storage
- Session-based authentication
- CSRF token validation
- Input validation and sanitization
- SQL injection prevention using parameterized queries
- Role-based access control (RBAC)

---

## 📄 Sample Pages

- **index.jsp** - Home page with featured products
- **login.jsp** - User login page
- **register.jsp** - User registration page
- **products.jsp** - Product listing page
- **product-detail.jsp** - Individual product details
- **cart.jsp** - Shopping cart page
- **checkout.jsp** - Order confirmation page
- **admin-dashboard.jsp** - Admin panel
- **admin-products.jsp** - Product management
- **admin-orders.jsp** - Order management

---

## 🧪 Testing

### Manual Testing
1. Create test user accounts
2. Test product browsing and filtering
3. Test shopping cart functionality
4. Test order placement and confirmation
5. Test admin operations

### Test Scenarios
- User registration and login
- Product search and filtering
- Cart operations (add, update, remove)
- Order placement and payment
- Admin product management
- Order status updates

---

## 🐛 Common Issues & Troubleshooting

**Issue: Database connection fails**
- Verify MySQL is running
- Check db.properties configuration
- Ensure database exists and credentials are correct

**Issue: Servlets not responding**
- Check Tomcat is running
- Verify servlet mappings in web.xml
- Check application deployment

**Issue: JSP pages not rendering**
- Clear Tomcat work directory
- Rebuild and redeploy application
- Check JSP syntax errors

---

## 🚀 Future Enhancements

- [ ] Add payment gateway integration (Stripe, PayPal)
- [ ] Email notifications for orders
- [ ] Advanced search and filtering
- [ ] User review and rating system
- [ ] Wishlist feature
- [ ] Inventory management alerts
- [ ] PDF invoice generation
- [ ] REST API migration
- [ ] Mobile app development

---

## 📄 License

This project is open source and available under the MIT License.

---

## 📧 Contact

**Author:** Kishore Reddy  
**Email:** kishoreankireddypalle@gmail.com  
**GitHub:** [Kishore-Reddy47](https://github.com/Kishore-Reddy47)

---

**Built with ❤️ using Java Servlets & JSP**
