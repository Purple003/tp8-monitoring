# Supervision et Journalisation (Logging + Actuator + Prometheus + Grafana)

##  Description
Ce projet démontre l'implémentation d'une stack complète de monitoring pour une application Spring Boot, depuis l'instrumentation jusqu'à la visualisation et l'alerting.

## Architecture

```mermaid
graph LR
    A[Application<br/>Spring Boot] --> B[Prometheus]
    B --> C[Grafana]
    C --> D[Dashboards]
    
    style A fill:#4CAF50
    style B fill:#F44336
    style C fill:#9C27B0
    style D fill:#00BCD4
```

**Flux des données :**
1. L'application Spring Boot expose ses métriques via Actuator  
2. Prometheus scrape régulièrement l'endpoint `/actuator/prometheus`  
3. Grafana se connecte à Prometheus pour visualiser les données  
4. Les alertes sont configurées dans Prometheus et Grafana  

## Fonctionnalités Implémentées

### Monitoring de Base
- **Spring Boot Actuator** - Endpoints de santé et métriques  
- **Métriques JVM** - Mémoire, CPU, threads, garbage collection  
- **Métriques HTTP** - Temps de réponse, taux d'erreur, compteurs de requêtes  
- **Métriques personnalisées** - Compteurs business personnalisés  

### Stack de Supervision
- **Prometheus** - Collecte et stockage des métriques  
- **Grafana** - Visualisation via dashboards interactifs  
- **Alerting** - Système d'alertes progressives  
- **Logging structuré** - Centralisation et formatage des logs  

### Bonnes Pratiques DevOps
- **Configuration scalable** - Intervalle de scraping à 5s  
- **Alertes multi-niveaux** - Warning/Critical avec seuils progressifs  
- **Conteneurisation** - Docker Compose pour l'orchestration  
- **Export standardisé** - Format Prometheus via Micrometer  

##  Stack Technologique

| Composant | Version | Rôle |
|-----------|----------|------|
| **Spring Boot** | 3.5.7 | Framework application |
| **Java** | 21 | Langage de programmation |
| **Spring Boot Actuator** | 3.5.7 | Exposition des métriques |
| **Micrometer Prometheus** | 1.15.5 | Export des métriques au format Prometheus |
| **Prometheus** | 3.7.3 | Collecte et stockage des métriques |
| **Grafana** | Latest | Visualisation et dashboards |
| **Docker** | 24+ | Conteneurisation |
| **Maven** | 3.6+ | Gestion des dépendances |

##  Structure du Projet

<img width="504" height="789" alt="Screenshot 2025-11-09 000152" src="https://github.com/user-attachments/assets/9108026e-22c2-409b-9e9e-123aebb1dc05" />

##  Démarrage Rapide

### Prérequis
- **Java 21** ou supérieur  
- **Maven 3.6+**  
- **Docker** (optionnel pour la version conteneurisée)

### Installation Manuelle

#### 1. Cloner et builder le projet
```bash
git clone https://github.com/Purple003/tp8-monitoring.git
cd tp8-monitoring
mvn clean package
```

#### 2. Démarrer l'application Spring Boot
```bash
mvn spring-boot:run
```
#### 3. Démarrer Prometheus
```bash
cd prometheus-3.7.3.windows-amd64
./prometheus.exe --config.file=prometheus.yml
```


#### 4. Démarrer Grafana
- Accédez à http://localhost:3000
- Identifiants : admin / admin

Installation avec Docker
```bash
docker-compose up -d
```
#### URLs d'Accès
| Service | URL | Description |
|---------|-----|-------------|
| **Application Spring Boot** | http://localhost:8080 | Application principale |
| **Actuator Health** | http://localhost:8080/actuator/health | Santé de l'application |
| **Prometheus Metrics** | http://localhost:8080/actuator/prometheus | Export métriques |
| **Prometheus UI** | http://localhost:9090 | Interface Prometheus |
| **Grafana** | http://localhost:3000 | Dashboards Grafana |

#### Configuration Prometheus
- Lancer Prometheus
<img width="1918" height="629" alt="Screenshot 2025-11-08 180224" src="https://github.com/user-attachments/assets/5815cd48-c26e-4ed0-bb58-f7578aafc4fa" />
- Exemple de requêtes PromQL
```promql
jvm_memory_used_bytes"}
```
<img width="1869" height="773" alt="Screenshot 2025-11-08 183012" src="https://github.com/user-attachments/assets/990c1fb5-11c2-480c-9a41-883fc3a5fa4a" />

#### Dashboards Grafana
<img width="1862" height="876" alt="Screenshot 2025-11-08 194022" src="https://github.com/user-attachments/assets/83bb0b79-22d8-4a42-bf7c-301aba0a3687" />

#### Application Spring Boot
<img width="687" height="297" alt="Screenshot 2025-11-08 182426" src="https://github.com/user-attachments/assets/d0e50a47-6603-4419-9052-07a38eee8dff" />


### Tests et Vérifications

# Test endpoints
- curl http://localhost:8080/hello
- curl http://localhost:8080/process
- curl http://localhost:8080/actuator/health



#### Configuration Grafana
##### Ajouter la source de données :
- Aller dans Configuration → Data Sources → Add data source
- Sélectionner Prometheus
-  URL : http://prometheus:9090 (Docker) ou http://localhost:9090 (local)
<img width="1919" height="949" alt="Screenshot 2025-11-08 194358" src="https://github.com/user-attachments/assets/33e8f434-cb31-4ef0-a899-b3e01085e31d" />

##### Importer un dashboard :
- Créer un nouveau dashboard
- Ou importer un dashboard existant (ID 4701 pour Spring Boot)

### Auteur
Arroche Aya
