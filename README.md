# Portfolio Website – Muhammad Shameer

Dynamic personal portfolio website with a PHP, MySQL and PDO-based admin CMS.

[![Live Website](https://img.shields.io/badge/Live%20Website-Visit-0A66C2?style=for-the-badge&logo=googlechrome&logoColor=white)](https://shameer-developer-portfolio.great-site.net)
![PHP](https://img.shields.io/badge/php-%23777BB4.svg?style=for-the-badge&logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/mysql-4479A1.svg?style=for-the-badge&logo=mysql&logoColor=white)
![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E)

🌐 **Live:** [shameer-developer-portfolio.great-site.net](https://shameer-developer-portfolio.great-site.net)

## 🏗️ System Architecture

The portfolio website uses PHP and MySQL with a dynamic Content Management System (CMS). The architecture separates the public-facing portfolio, admin panel, database operations, and file management.

```mermaid
flowchart TD
    U["Users / Visitors"]

    U --> P["Public Portfolio"]
    U --> A["Admin CMS"]

    subgraph FRONTEND["Presentation Layer"]
        P --> I["index.php"]
        A --> L["admin/login.php"]
        A --> D["admin/dashboard.php"]
        A --> M["Admin Management Pages"]
    end

    subgraph BACKEND["PHP Application Layer"]
        I --> C["Contact Form Processing"]
        D --> AUTH["Session Authentication"]
        M --> CRUD["CRUD Operations"]
        C --> DB
        CRUD --> DB
        AUTH --> DB
    end

    subgraph CONFIG["Database Connection"]
        DB["config/database.php"]
        DB --> PDO["PHP PDO Connection"]
    end

    subgraph STORAGE["Data and File Storage"]
        PDO --> MYSQL[("MySQL Database")]
        CRUD --> UP["includes/upload_helper.php"]
        UP --> FILES["uploads/images and documents"]
    end

    subgraph ASSETS["Frontend Assets"]
        I --> CSS["assets/css/style.css"]
        I --> JS["assets/js/script.js"]
        I --> IMG["assets/images"]
        D --> ADMINCSS["assets/css/admin.css"]
        M --> SIDEBAR["includes/admin_sidebar.php"]
    end
```

### Main Technologies

- **Frontend:** HTML, CSS, JavaScript
- **Backend:** PHP
- **Database:** MySQL
- **Database Connectivity:** PDO
- **Authentication:** PHP Sessions and Password Hashing
- **Security:** CSRF Protection and Prepared Statements
- **Hosting:** InfinityFree

### Main Features

- Dynamic personal portfolio
- Secure administrator login
- Content Management System (CMS)
- Portfolio content management
- Project, skills, education and experience management
- Contact form with database storage
- Image and document uploads
- Responsive user interface

### More diagrams

Data model, contact form security steps, admin login sequence and file uploads:
[docs/WORKFLOWS.md](docs/WORKFLOWS.md)

## 👨‍💻 Author

**Muhammad Shameer** – BSCS student at NUML Islamabad

- Portfolio: [shameer-developer-portfolio.great-site.net](https://shameer-developer-portfolio.great-site.net)
- GitHub: [@M-Shameer](https://github.com/M-Shameer)
