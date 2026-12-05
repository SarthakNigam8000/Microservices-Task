# Microservices-Task

## Overview
This document provides details on testing various services after running the `docker-compose` file. These services include User, Product, Order, and Gateway Services. Each service has its own endpoints for testing purposes.

---

## Services and Endpoints

### **User Service**
- **Base URL:** `http://localhost:3000`
- **Endpoints:**
  - **List Users:**  
    ```
    curl http://localhost:3000/users
    ```
    Or open in your browser: [http://localhost:3000/users](http://localhost:3000/users)
    <img width="358" height="381" alt="Screenshot 2026-12-05 at 5 15 29 PM" src="https://github.com/user-attachments/assets/1faf8e38-051d-452c-8e81-a7f94d74c326" />


---

### **Product Service**
- **Base URL:** `http://localhost:3001`
- **Endpoints:**
  - **List Products:**  
    ```
    curl http://localhost:3001/products
    ```
    Or open in your browser: [http://localhost:3001/products](http://localhost:3001/products)
<img width="332" height="424" alt="Screenshot 2026-12-05 at 5 16 17 PM" src="https://github.com/user-attachments/assets/c0632282-b8c6-484c-80f5-3f9a6edcff72" />

---

### **Order Service**
- **Base URL:** `http://localhost:3002`
- **Endpoints:**
  - **List Orders:**  
    ```
    curl http://localhost:3002/orders
    ```
    Or open in your browser: [http://localhost:3002/orders](http://localhost:3002/orders)
<img width="339" height="185" alt="Screenshot 2026-12-05 at 5 16 48 PM" src="https://github.com/user-attachments/assets/bb32a28d-bee4-424f-8a34-60713923d18d" />

---

### **Gateway Service**
- **Base URL:** `http://localhost:3003/api`
- **Endpoints:**
  - **Users:**  
    ```
    curl http://localhost:3003/api/users
    ```
    <img width="439" height="390" alt="Screenshot 2026-12-05 at 5 11 47 PM" src="https://github.com/user-attachments/assets/18f60ec3-f6f8-4cc4-8b99-a466773d9f58" />

  - **Products:**  
    ```
    curl http://localhost:3003/api/products
    ```
    <img width="350" height="398" alt="Screenshot 2026-12-05 at 5 12 41 PM" src="https://github.com/user-attachments/assets/d3205c3d-22e6-4aed-91a1-f3eebb5a8684" />

  - **Orders:**  
    ```
    curl http://localhost:3003/api/orders
    ```
    <img width="343" height="229" alt="Screenshot 2026-12-05 at 5 13 39 PM" src="https://github.com/user-attachments/assets/30c1eb1c-b314-445a-8416-748c43acb9f8" />
---

## Instructions
1. Start all services using the `docker-compose` file:
   ```
   docker-compose up
   ```
   <img width="1562" height="691" alt="Screenshot 2026-12-05 at 4 41 25 PM" src="https://github.com/user-attachments/assets/81d917d0-ae5e-43bf-a4d7-5f0f99d8dafe" />

2. Once the services are running, use the above endpoints to verify the functionality.
<img width="2176" height="631" alt="Screenshot 2026-12-05 at 4 41 46 PM" src="https://github.com/user-attachments/assets/65cc2a76-7789-4c76-ad7f-fc57c5b1e362" />

<img width="2175" height="650" alt="Screenshot 2026-12-05 at 4 48 01 PM" src="https://github.com/user-attachments/assets/7af1cd41-96e1-4b8d-8a10-c01ec3b61a17" />

Happy testing!

