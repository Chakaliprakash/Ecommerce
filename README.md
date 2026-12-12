<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&height=170&color=0:111827,55:164e63,100:0f766e&text=Ecommerce&fontColor=ffffff&fontSize=38&fontAlignY=42&desc=Project%20Overview%20%7C%20Prakash%20Chakali&descAlignY=67&descSize=14" width="100%" alt="Ecommerce banner"/>

[![Stars](https://img.shields.io/github/stars/Chakaliprakash/Ecommerce?style=flat-square)](https://github.com/Chakaliprakash/Ecommerce/stargazers) [![Forks](https://img.shields.io/github/forks/Chakaliprakash/Ecommerce?style=flat-square)](https://github.com/Chakaliprakash/Ecommerce/forks) [![Last Commit](https://img.shields.io/github/last-commit/Chakaliprakash/Ecommerce?style=flat-square)](https://github.com/Chakaliprakash/Ecommerce/commits)

# E-commerce

<p><em>A full-stack shopping application combining a React interface, Spring Boot APIs, secure authentication, and product workflows.</em></p>

[Repository](https://github.com/Chakaliprakash/Ecommerce) · [Issues](https://github.com/Chakaliprakash/Ecommerce/issues) · [Developer portfolio](https://prakash-chakali-portfolio.vercel.app/)

<sub>Prakash Chakali · Project documentation</sub>

</div>

---

## Features

- User registration and login.
- Product listing and product details.
- Product creation and updates, including image uploads.
- Shopping cart and checkout interface.
- JWT-based authentication and secured backend routes.

## Architecture

```text
React + Vite → Spring Boot REST API → Spring Data JPA → MySQL
```

## Technology Stack

- Java 21 and Spring Boot
- Spring Security and JWT
- Spring Data JPA and MySQL
- React, Vite, Axios, and Bootstrap
- GitHub Actions for frontend and backend CI workflows

## Run Locally

### Backend

```bash
cd "Ecomerce Backend"
./mvnw spring-boot:run
```

Configure the MySQL database and required application settings before starting the backend. On Windows, use `mvnw.cmd spring-boot:run`.

### Frontend

```bash
cd "Ecomerce Frontend"
npm install
npm run dev
```

Configure the frontend API base URL to match the backend address.

## Security

Use unique local credentials and a strong JWT signing secret. Do not commit production credentials or real secrets.

## Author

[Prakash Chakali](https://github.com/Chakaliprakash)

