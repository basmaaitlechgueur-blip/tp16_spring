# TP8 — Supervision et Journalisation avec Spring Boot

> Stack complète d'observabilité : **Spring Boot Actuator** + **Prometheus** + **Grafana**

---

## Contexte

Ce TP met en place une chaîne de supervision applicative complète. L'objectif est de rendre une application Spring Boot **observable** : exposer ses métriques internes, les collecter avec Prometheus, et les visualiser en temps réel avec Grafana.

---

## Stack technique

| Outil | Rôle | Port |
|---|---|---|
| Spring Boot 3.x | Application supervisée | `8081` |
| Spring Boot Actuator | Exposition des métriques | `/actuator/*` |
| Micrometer + Prometheus | Export des métriques au format Prometheus | `/actuator/prometheus` |
| Prometheus | Collecte des métriques (scrape toutes les 5s) | `9090` |
| Grafana | Visualisation et tableaux de bord | `3000` |

---

## Structure du projet
```
src/main/java/ma/ens/tp8monitoring
 ├── Tp8MonitoringApplication.java
 ├── controller/
 │     └── DemoController.java
 └── service/
       └── DemoService.java
```

---

## Dépendances Maven (`pom.xml`)
```xml

    org.springframework.boot
    spring-boot-starter-web



    org.springframework.boot
    spring-boot-starter-actuator



    io.micrometer
    micrometer-registry-prometheus
    runtime



    org.projectlombok
    lombok
    true

```

---

## Configuration (`application.properties`)
```properties
server.port=8081

# Actuator
management.endpoints.web.exposure.include=*
management.endpoint.health.show-details=always
management.endpoint.metrics.enabled=true
management.endpoints.web.base-path=/actuator
management.info.env.enabled=true
management.endpoint.prometheus.enabled=true
management.prometheus.metrics.export.enabled=true

# App info
info.app.name=Spring Monitoring App
info.app.version=1.0.0
info.app.description=TP8 Supervision et Logging Spring Boot

# Logging
logging.level.root=INFO
logging.level.ma.ens.tp8monitoring=DEBUG
logging.file.name=logs/application.log
logging.pattern.console=%d{HH:mm:ss} [%t] %-5level %logger{36} - %msg%n

# Tag Prometheus
management.metrics.tags.application=tp8-monitoring
```

---

## Code source

### Contrôleur
```java
@RestController
public class DemoController {

    private final DemoService service;

    public DemoController(DemoService service) {
        this.service = service;
    }

    @GetMapping("/process")
    public String process() {
        return service.processData();
    }
}
```

### Service
```java
@Service
public class DemoService {
    private static final Logger logger = LoggerFactory.getLogger(DemoService.class);

    public String processData() {
        Metrics.counter("custom.requests.count").increment();
        logger.info("Démarrage du traitement des données");
        try {
            Thread.sleep(500);
        } catch (InterruptedException e) {
            logger.error("Erreur dans le traitement", e);
        }
        logger.info("Traitement terminé avec succès");
        return "Traitement effectué";
    }
}
```

---

## Configuration Prometheus (`prometheus.yml`)
```yaml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: 'spring-boot-app'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['localhost:8081']
```

---

## Endpoints disponibles

| URL | Description |
|---|---|
| `http://localhost:8081/process` | Endpoint métier simulé |
| `http://localhost:8081/actuator/health` | État de santé de l'application |
| `http://localhost:8081/actuator/metrics` | Liste de toutes les métriques |
| `http://localhost:8081/actuator/prometheus` | Métriques au format Prometheus |
| `http://localhost:9090` | Interface Prometheus |
| `http://localhost:3000` | Interface Grafana |

---

## Exemples de requêtes PromQL
```promql
# Mémoire JVM utilisée
jvm_memory_used_bytes{instance="localhost:8081"}

# Requêtes HTTP par seconde
rate(http_server_requests_seconds_count[1m])

# Compteur personnalisé
custom_requests_count_total
```

---

## Captures d'écran

### Prometheus — Target UP

<img width="1920" height="1080" alt="Screenshot (1235)" src="https://github.com/user-attachments/assets/7dab3cac-3799-42a1-8a07-6c30ee4bb3ff" />


### Grafana — Dashboard JVM

><img width="1920" height="1037" alt="Screenshot (1247)" src="https://github.com/user-attachments/assets/fdecacda-31de-47b9-bd38-4520997a8064" />


---


## Lancement
```bash
# 1. Démarrer l'application Spring Boot
./mvnw spring-boot:run

# 2. Démarrer Prometheus
./prometheus.exe --config.file=prometheus.yml

# 3. Démarrer Grafana
./bin/grafana-server.exe
```

---

## Compétences acquises

- Mise en place de **Spring Boot Actuator** pour l'exposition des métriques
- Configuration du **logging structuré** avec fichier de sortie
- Intégration de **Micrometer** et export au format Prometheus
- Déploiement et configuration de **Prometheus** (scrape, PromQL)
- Création de **tableaux de bord Grafana** avec source de données Prometheus
- Ajout de **métriques personnalisées** via `Metrics.counter()`

---
## Déploiement Docker
```bash
./mvnw package -DskipTests
docker-compose up -d
```
<img width="1920" height="1080" alt="Screenshot (1248)" src="https://github.com/user-attachments/assets/ed3a5791-14ce-45a0-a813-71d766d61ece" />

| Service | URL |
|---|---|
| Spring Boot App | http://localhost:8081 |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

> Grafana : login `admin` / `admin`
<img width="1920" height="932" alt="Screenshot (1240)" src="https://github.com/user-attachments/assets/4c5a6c52-078d-4f44-9f0c-b2a21aa4e124" />
---
## Auteur
---
AIT LECHGUEUR BASMA
