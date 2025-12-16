# 🚀 Sales-Savvy

**Sales-Savvy** is a full-stack sales management application built with **Java Spring Boot** (backend) and optionally a frontend (if integrated). It helps businesses manage products, customers, orders, and sales workflows with simplicity and efficiency.

## 🌟 Features

- ✅ User authentication and role-based access control
- ✅ Product catalog management
- ✅ Order and sales management
- ✅ RESTful APIs with Spring Boot
- ✅ MySQL integration for persistent storage
- ✅ Clean and modular architecture

## 🧠 Motivation

Sales-Savvy was built to demonstrate a scalable sales management system using modern Java frameworks. This project helps developers understand:

- How backend microservices are structured with Spring Boot
- Using JWT for secure authentication
- Relating business logic with REST APIs
- Integrating with relational databases

## 📦 Technologies Used

| Layer   | Tech                         |
|--------:|------------------------------|
| Backend | Java, Spring Boot            |
| Database| MySQL                        |
| Build   | Maven                        |
| Security| Spring Security (JWT)        |
| API     | RESTful Services             |

## 🛠️ Getting Started

### 📌 Prerequisites

Make sure you have installed:

- Java JDK 11 or above
- Maven
- MySQL running locally or remotely

### 🔧 Installation

1. **Clone the repo**

```bash
git clone https://github.com/hemanth-devzone/Sales-Savvy.git
cd Sales-Savvy
```

2. Create & configure database

```sql
-- Create a MySQL database (example name: sales_savvy)
CREATE DATABASE sales_savvy;
```

Update connection settings in `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/sales_savvy
spring.datasource.username=your_username
spring.datasource.password=your_password
```

If a SQL script is included, run it:

```bash
mysql -u your_username -p sales_savvy < salessavvy.sql
```

3. Build & run the project

```bash
mvn clean install
mvn spring-boot:run
```

The application should now be running on:

```
http://localhost:8080
```

## 🚀 Usage

Once the app is running:

- Use tools like Postman or `curl` to interact with the APIs
- Register users and authenticate to receive JWT tokens
- Access protected routes by including the JWT token in request headers

## 🧪 API Endpoints (Examples)

| Method | Endpoint             | Description                 |
|--------|----------------------|-----------------------------|
| POST   | /api/auth/signup     | Register a new user         |
| POST   | /api/auth/login      | Authenticate & get JWT      |
| GET    | /api/products        | List all products           |
| POST   | /api/orders          | Create a new order          |

Update these endpoint examples based on your actual API routes.

## 📁 Project Structure

```
Sales-Savvy/
├── src/
│   ├── main/
│   │   ├── java/
│   │   └── resources/
│   └── test/
├── pom.xml
├── salessavvy.sql
└── README.md
```

## 🤝 Contributing

Contributions are always welcome!

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/YourFeature`)
3. Commit your changes (`git commit -m "Add YourFeature"`)
4. Push (`git push origin feature/YourFeature`)
5. Open a Pull Request

## 📝 License

This project is open-source. Add your preferred license here or include a `LICENSE` file.

