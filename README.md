# Car Management System — Microservices Architecture  
Un système complet de gestion de voitures basé sur une architecture microservices, sécurisé avec JWT, orchestré via une API Gateway, documenté avec Swagger, et développé avec Spring Boot 4 / Spring Cloud.

-----

# Architecture du projet

```
car-management-system/
│
├── api-gateway/          → Gateway WebFlux + JWT Filter
├── auth-service/         → Authentification + génération JWT
├── car-service/          → Gestion des voitures (CRUD)
├── rental-service/       → Gestion des locations
└── discovery-service/    → Eureka Server (si utilisé)
```

Chaque service tourne sur un port différent :

| Service            | Port  |
|-------------------|-------|
| API Gateway        | 8080  |
| Auth Service       | 8081  |
| Car Service        | 8082  |
| Rental Service     | 8083  |

---

# Sécurité & Authentification

Le système utilise :

- JWT pour l’authentification
- Spring Security 7
- Rôles : USER / ADMIN
- Gateway qui valide le token avant de router les requêtes
- Chaque microservice valide aussi le token via un `OncePerRequestFilter`

# Exemple de payload JWT :

```json
{
  "sub": "yassine",
  "role": "ADMIN",
  "iat": 1710000000,
  "exp": 1710500000
}
```

---

# Documentation API (Swagger)

Chaque microservice expose sa documentation :

- Car Service → `http://localhost:8082/swagger-ui/index.html`
- Rental Service → `http://localhost:8083/swagger-ui/index.html`
- Auth Service → `http://localhost:8081/swagger-ui/index.html`

Swagger est configuré pour être **accessible sans authentification**.

---

# Car Service — Exemple d’API

# GET /api/cars  
Récupère la liste des voitures (JWT requis)

# POST /api/cars  
Créer une voiture (rôle ADMIN requis)

Exemple JSON :

```json
{
  "make": "Toyota",
  "model": "Corolla",
  "year": 2022,
  "price": 20000
}
```

---

#Auth Service — Exemple d’API

# POST /api/auth/register  
Créer un utilisateur

# POST /api/auth/login  
Retourne un JWT :

```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6..."
}
```

---

Technologies utilisées

- Java 17
- Spring Boot 4
- Spring Security 7
- Spring Cloud Gateway
- Spring WebFlux (Gateway)
- Spring MVC (Services)
- Spring Data JPA
- Hibernate
- PostgreSQL
- Swagger / Springdoc OpenAPI
- JWT (jjwt 0.11.5)

---

# Lancer le projet

# 1. Cloner le repo
```bash
git clone https://github.com/YassineMenfaa/Car-Management-System.git
cd car-management-system
```

### 2. Démarrer les services (ordre recommandé)
```bash
cd discovery-service
mvn spring-boot:run

cd ../auth-service
mvn spring-boot:run

cd ../car-service
mvn spring-boot:run

cd ../rental-service
mvn spring-boot:run

cd ../api-gateway
mvn spring-boot:run
```

---

# Tests via Postman

# 1. Login (obtenir un token)
POST → `/api/auth/login`

# 2. Ajouter le token dans les headers
```
Authorization: Bearer <token>
```

# 3. Appeler les endpoints protégés
Exemple :
```
POST http://localhost:8082/api/cars
```
