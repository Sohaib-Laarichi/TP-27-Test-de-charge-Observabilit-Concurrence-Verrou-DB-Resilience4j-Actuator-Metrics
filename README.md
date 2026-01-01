# TP 27 : Test de charge & Observabilité

**Concurrence + Verrou DB + Resilience4j + Actuator Metrics**

## 📚 Vue d'ensemble

Ce projet démontre les concepts clés de la gestion des systèmes distribués, notamment:

- **Gestion de la concurrence** avec des verrous de base de données pessimistes
- **Résilience** grâce à Resilience4j (Circuit Breaker + Retry)
- **Observabilité** via Spring Boot Actuator
- **Tests de charge** pour valider le comportement sous forte concurrence

## 🏗 Architecture

Le projet est composé de **microservices Spring Boot** déployés avec Docker:

```
┌─────────────────────────────────────────┐
│         Load Test Script                │
│      (loadtest.ps1 / .sh)               │
└──────────────┬──────────────────────────┘
               │
     ┌─────────┼──────────┐
     ▼         ▼          ▼
┌─────────┐ ┌─────────┐ ┌─────────┐
│ Book    │ │ Book    │ │ Book    │
│ Service │ │ Service │ │ Service │
│  :8081  │ │  :8083  │ │  :8084  │
└────┬────┘ └────┬────┘ └────┬────┘
     │           │           │
     └───────────┼───────────┘
                 │
        ┌────────┼────────┐
        ▼                 ▼
   ┌────────┐       ┌──────────┐
   │ MySQL  │       │ Pricing  │
   │  :3306 │       │ Service  │
   └────────┘       │  :8082   │
                    └──────────┘
```

### Services

1. **Book Service** (3 instances: 8081, 8083, 8084)
   - Gère l'inventaire des livres
   - Utilise des **verrous pessimistes** (`PESSIMISTIC_WRITE`) pour éviter les conditions de course
   - Consomme le Pricing Service avec Resilience4j
   - Expose des métriques Actuator

2. **Pricing Service** (8082)
   - Fournit les prix des livres
   - Simule des pannes aléatoires (30% de taux d'échec)
   - Permet de forcer des pannes via le paramètre `?fail=true`

3. **MySQL** (3306)
   - Base de données partagée entre les 3 instances de Book Service
   - Permet de tester les conflits de concurrence réels

## 🔑 Concepts clés implémentés

### 1. Verrous de base de données (DB Locks)

**Fichier**: [`BookRepository.java`](c:/Users/Dark/Desktop/5iir/TP-27/book-service/src/main/java/com/example/bookservice/repo/BookRepository.java)

```java
@Lock(LockModeType.PESSIMISTIC_WRITE)
@Query("select b from Book b where b.id = :id")
Optional<Book> findByIdForUpdate(@Param("id") Long id);
```

- 🔒 **Verrou pessimiste** : garantit qu'un seul thread peut modifier un livre à la fois
- ✅ Évite les problèmes de **race condition** lors des emprunts simultanés
- 🎯 Utilisé dans la transaction `borrow()` pour décrementer le stock de façon sécurisée

### 2. Resilience4j - Circuit Breaker + Retry

**Fichier**: [`PricingClient.java`](c:/Users/Dark/Desktop/5iir/TP-27/book-service/src/main/java/com/example/bookservice/service/PricingClient.java)

```java
@Retry(name = "pricing")
@CircuitBreaker(name = "pricing", fallbackMethod = "fallbackPrice")
public double getPrice(long bookId) { ... }
```

**Configuration** ([`application.yml`](c:/Users/Dark/Desktop/5iir/TP-27/book-service/src/main/resources/application.yml)):
- **Retry**: 3 tentatives max, 300ms entre chaque
- **Circuit Breaker**: 
  - Fenêtre glissante de 10 appels
  - Seuil d'échec: 50%
  - État OPEN pendant 10s
  - Fallback: retourne prix 0.0

### 3. Spring Boot Actuator

**Endpoints exposés** (`:8081/actuator`, `:8082/actuator`):

- `/health` - État de santé des services
- `/info` - Informations sur l'application

Utilisé pour:
- ✅ Les **health checks** Docker
- 📊 La surveillance de l'état des services
- 🔍 Le debugging en production

### 4. Tests de charge

**Fichier**: [`loadtest.ps1`](c:/Users/Dark/Desktop/5iir/TP-27/loadtest.ps1) (Windows) / [`loadtest.sh`](c:/Users/Dark/Desktop/5iir/TP-27/loadtest.sh) (Linux/Mac)

Execute 50 requêtes parallèles d'emprunt de livre réparties sur les 3 instances:

```powershell
.\loadtest.ps1 -BookId 1 -Requests 50
```

**Résultats attendus**:
- ✅ **Success (200)**: Emprunts réussis
- ⚠️ **Conflict (409)**: Stock épuisé (comportement normal)
- 🔄 **Autres**: Erreurs réseau ou timeout

## 🚀 Démarrage rapide

### Prérequis

- Docker & Docker Compose
- Java 17+ (pour build local)
- Maven (pour build local)

### 1. Démarrer les services

```bash
docker-compose up --build
```

Attendez que tous les services soient **healthy**:
- ✅ MySQL (port 3306)
- ✅ Pricing Service (port 8082)
- ✅ Book Service x3 (ports 8081, 8083, 8084)

### 2. Créer un livre

```bash
curl -X POST http://localhost:8081/api/books \
  -H "Content-Type: application/json" \
  -d '{"title":"Clean Code","author":"Robert C. Martin","stock":10}'
```

### 3. Vérifier le stock

```bash
curl http://localhost:8081/api/books
```

### 4. Emprunter un livre (manuel)

```bash
curl -X POST http://localhost:8081/api/books/1/borrow
```

**Réponse**:
```json
{
  "id": 1,
  "title": "Clean Code",
  "stockLeft": 9,
  "price": 55.0
}
```

### 5. Lancer le test de charge

**Windows (PowerShell)**:
```powershell
.\loadtest.ps1 -BookId 1 -Requests 50
```

**Linux/Mac**:
```bash
./loadtest.sh 1 50
```

## 📊 Scénarios de test

### Test 1: Concurrence sans verrou

❌ Sans `@Lock(PESSIMISTIC_WRITE)`, plusieurs requêtes peuvent lire le même stock simultanément et créer des **conditions de course**.

### Test 2: Concurrence avec verrou

✅ Avec `@Lock(PESSIMISTIC_WRITE)`, les transactions sont sérialisées. Le stock est toujours cohérent.

### Test 3: Résilience du Pricing Service

Le Pricing Service simule des pannes aléatoires (30%):

1. **Retry** tente 3 fois avec 300ms d'attente
2. Si échec persistant → **Circuit Breaker** s'ouvre
3. Requêtes suivantes utilisent le **fallback** (prix = 0.0)
4. Après 10s, le circuit repasse en **HALF_OPEN** pour tester la récupération

**Tester une panne forcée**:
```bash
curl "http://localhost:8082/api/prices/1?fail=true"
```

## 🔍 Monitoring

### Health Check

```bash
curl http://localhost:8081/actuator/health
```

**Réponse**:
```json
{
  "status": "UP",
  "components": {
    "db": {"status": "UP"},
    "diskSpace": {"status": "UP"},
    "ping": {"status": "UP"}
  }
}
```

### Vérifier les 3 instances

```bash
curl http://localhost:8081/actuator/health
curl http://localhost:8083/actuator/health
curl http://localhost:8084/actuator/health
```

## 📁 Structure du projet

```
TP-27/
├── book-service/              # Service principal de gestion des livres
│   ├── src/main/java/
│   │   └── com/example/bookservice/
│   │       ├── domain/
│   │       │   └── Book.java              # Entité JPA avec decrementStock()
│   │       ├── repo/
│   │       │   └── BookRepository.java    # Verrou pessimiste
│   │       ├── service/
│   │       │   ├── BookService.java       # Logique métier @Transactional
│   │       │   └── PricingClient.java     # Circuit Breaker + Retry
│   │       └── web/
│   │           └── BookController.java    # API REST
│   ├── src/main/resources/
│   │   ├── application.yml                # Config Resilience4j + Actuator
│   │   └── application-docker.yml         # Config MySQL Docker
│   └── pom.xml                            # Resilience4j, Actuator, JPA
├── pricing-service/           # Service de tarification (avec pannes simulées)
│   ├── src/main/java/
│   │   └── com/example/pricingservice/
│   │       └── web/
│   │           └── PricingController.java # Simule 30% d'échecs
│   ├── src/main/resources/
│   │   └── application.yml                # Actuator health
│   └── pom.xml
├── docker-compose.yml         # 3 book-service + pricing + MySQL
├── loadtest.ps1               # Script de test de charge (Windows)
├── loadtest.sh                # Script de test de charge (Linux/Mac)
└── README.md                  # Ce fichier
```

## 🛠 Technologies utilisées

| Technologie | Version | Usage |
|------------|---------|-------|
| **Spring Boot** | 3.2.1 / 4.0.1 | Framework principal |
| **Spring Data JPA** | - | ORM et verrous DB |
| **Resilience4j** | 2.2.0 | Circuit Breaker + Retry |
| **Spring Boot Actuator** | - | Métriques et health checks |
| **MySQL** | 8.4 | Base de données |
| **Docker** | - | Containerisation |
| **Maven** | - | Build |

## 📝 Concepts pédagogiques

### Pourquoi 3 instances de Book Service?

- **Tester la concurrence réelle** : plusieurs processus accèdent à la même DB
- **Simuler un environnement de production** avec load balancing
- **Démontrer l'importance des verrous** pour maintenir la cohérence

### Pourquoi les pannes simulées?

- **Tester la résilience** des patterns Resilience4j
- **Observer le comportement** du Circuit Breaker et Retry
- **Comprendre le fallback** en cas de défaillance d'un service dépendant

### Transaction vs Verrou

- `@Transactional` garantit l'atomicité (tout ou rien)
- `@Lock(PESSIMISTIC_WRITE)` garantit qu'un seul thread modifie l'entité
- Les deux sont nécessaires pour éviter les race conditions

## 🎯 Objectifs d'apprentissage

✅ Comprendre les **problèmes de concurrence** en microservices  
✅ Maîtriser les **verrous de base de données** (pessimiste vs optimiste)  
✅ Implémenter des **patterns de résilience** (Circuit Breaker, Retry, Fallback)  
✅ Utiliser **Spring Boot Actuator** pour l'observabilité  
✅ Réaliser des **tests de charge** pour valider la robustesse  
✅ Déployer des **architectures multi-instances** avec Docker Compose

## 🐛 Troubleshooting

### Les services ne démarrent pas

```bash
docker-compose down -v
docker-compose up --build
```

### MySQL ne se connecte pas

Vérifiez que MySQL est healthy:
```bash
docker-compose ps
```

### Les tests de charge échouent tous

1. Vérifiez qu'un livre existe avec stock > 0
2. Augmentez le stock: `UPDATE book SET stock = 100 WHERE id = 1`

### Circuit Breaker toujours OPEN

Le Pricing Service simule 30% d'échecs. Si le circuit est ouvert:
- Attendez 10s (waitDurationInOpenState)
- Le circuit passera en HALF_OPEN et tentera de récupérer

## 📚 Références

- [Resilience4j Documentation](https://resilience4j.readme.io/)
- [Spring Boot Actuator](https://docs.spring.io/spring-boot/docs/current/reference/html/actuator.html)
- [JPA Locking](https://vladmihalcea.com/jpa-pessimistic-locking/)
- [Docker Compose](https://docs.docker.com/compose/)

---

**TP 27** - Test de charge & Observabilité  
*Concepts: Concurrence • Verrous DB • Resilience4j • Actuator Metrics*
