# Activité Pratique N°4 — Event Driven Architecture avec Kafka et Spring Cloud Stream

## Objectif

Mettre en place une architecture orientée événements avec Apache Kafka et Spring Cloud Stream :

- démarrer un broker Kafka et ZooKeeper avec Docker,
- publier des événements depuis une API REST (producer),
- consommer les événements d'un topic (consumer),
- produire des événements en continu (supplier),
- traiter le flux en temps réel avec Kafka Streams (comptage par page sur une fenêtre de 5 secondes),
- afficher les résultats en direct dans une page web (Server-Sent Events + Smoothie Charts).

## Technologies

- Java 21, Spring Boot 3.4.2, Maven
- Spring Cloud 2024.0.0 : Spring Cloud Stream, binders Kafka et Kafka Streams
- Apache Kafka et ZooKeeper (images `confluentinc/cp-kafka:7.3.0` et `confluentinc/cp-zookeeper:7.3.0`)
- Docker Compose
- Lombok
- Smoothie Charts (graphique temps réel)

## Architecture du projet

```
net.youssfi.springkafka
├── controllers/   PageEventController
├── events/        PageEvent
├── hanndlers/     PageEventHandler
└── SpringKafkaApplication
resources/
├── application.properties
└── static/index.html
compose.yml            ZooKeeper + broker Kafka
docker-compose.yml     copie identique de compose.yml
commands.txt           commandes Kafka utiles
```

Flux des événements :

```
GET /publish ──► topic choisi (ex. T1) ──► pageEventConsumer (affichage console)

pageEventSupplier (toutes les 200 ms) ──► T6 ──► kStream (count par page, fenêtre 5 s) ──► T7
                                                    │
                                                    └─► store "count-store" ──► GET /analytics (SSE) ──► index.html
```

| Service | Classe / fonction | Topic |
|---|---|---|
| Producer REST | `PageEventController#send` | topic donné en paramètre |
| Consumer Kafka | `PageEventHandler#pageEventConsumer` | `T1` |
| Supplier Kafka | `PageEventHandler#pageEventSupplier` | `T6` |
| Stream Processing | `PageEventHandler#kStream` | `T6` → `T7` |
| Analytics temps réel | `PageEventController#analytics` | store `count-store` |
| Application web | `static/index.html` | `/analytics` |

## Lancer le projet

1. Démarrer ZooKeeper et Kafka :

```powershell
docker compose -f compose.yml up -d
docker compose -f compose.yml ps
```

2. Compiler et lancer l'application (Java 21) :

```powershell
./mvnw -DskipTests package
java -jar target/spring-kafka-0.0.1-SNAPSHOT.jar
```

L'application démarre sur le port 8080. Les interfaces disponibles :

| Interface | URL |
|---|---|
| Dashboard temps réel | http://localhost:8080/ |
| Producer REST | http://localhost:8080/publish?name=P1&topic=T1 |
| Flux SSE | http://localhost:8080/analytics |

Le broker est accessible sur `localhost:9092` depuis la machine et sur `broker:9092` depuis un conteneur.

3. Arrêter :

```powershell
docker compose -f compose.yml down -v
```

## 1. Kafka et ZooKeeper avec Docker

Le fichier `compose.yml` déclare deux conteneurs : `zookeeper` et `broker`. Le broker expose le port `9092` et annonce deux listeners : `localhost:9092` pour la machine hôte et `broker:29092` pour le réseau Docker.

Les topics `T1`, `T6` et `T7` sont créés automatiquement au démarrage de l'application, ainsi que les topics internes de Kafka Streams (`spring-kafka-count-store-changelog` et `spring-kafka-count-store-repartition`) :

```powershell
docker exec broker kafka-topics --bootstrap-server broker:9092 --list
```

![Conteneurs Docker et topics Kafka](screenshots/01-docker-kafka.png)

Les commandes `kafka-console-producer` et `kafka-console-consumer` du fichier `commands.txt` permettent de tester le broker à la main :

```powershell
docker exec -it broker kafka-console-producer --bootstrap-server broker:9092 --topic test
docker exec -it broker kafka-console-consumer --bootstrap-server broker:9092 --topic test --from-beginning
```

## 2. L'événement PageEvent

Un événement représente la visite d'une page par un utilisateur :

```java
public record PageEvent(String name, String user, Date date, long duration) {
}
```

## 3. Producer REST (StreamBridge)

`PageEventController` utilise `StreamBridge` pour envoyer un événement vers le topic passé en paramètre :

```java
@GetMapping("/publish")
public PageEvent send(String name, String topic){
    PageEvent event = new PageEvent(name, Math.random()>0.5?"U1":"U2", new Date(), 10+new Random().nextInt(1000));
    streamBridge.send(topic, event);
    return event;
}
```

```powershell
curl.exe "http://localhost:8080/publish?name=P1&topic=T1"
```

![Producer REST](screenshots/02-rest-producer.png)

## 4. Consumer Kafka

Le bean `pageEventConsumer` (`Consumer<PageEvent>`) est lié au topic `T1` et affiche chaque événement reçu dans la console de l'application :

```properties
spring.cloud.stream.bindings.pageEventConsumer-in-0.destination=T1
```

![Consumer Kafka](screenshots/03-consumer-t1.png)

## 5. Supplier Kafka

Le bean `pageEventSupplier` (`Supplier<PageEvent>`) génère un événement aléatoire (page `P1` ou `P2`, utilisateur `U1` ou `U2`) toutes les 200 ms et l'envoie vers le topic `T6` :

```properties
spring.cloud.stream.bindings.pageEventSupplier-out-0.destination=T6
spring.cloud.stream.bindings.pageEventSupplier-out-0.producer.poller.fixed-delay=200
```

## 6. Traitement temps réel avec Kafka Streams

Le bean `kStream` (`Function<KStream<String, PageEvent>, KStream<String, Long>>`) lit le topic `T6`, regroupe les événements par nom de page, les compte sur une fenêtre de 5 secondes, garde le résultat dans le store `count-store` et publie les compteurs dans `T7` :

```java
stream
    .map((k,v)->new KeyValue<>(v.name(), 0L))
    .groupByKey(Grouped.with(Serdes.String(), Serdes.Long()))
    .windowedBy(TimeWindows.of(Duration.ofSeconds(5)))
    .count(Materialized.as("count-store"))
    .toStream()
    .map((k,v)->new KeyValue<>(k.key(), v));
```

```properties
spring.cloud.stream.bindings.kStream-in-0.destination=T6
spring.cloud.stream.bindings.kStream-out-0.destination=T7
spring.cloud.function.definition=pageEventConsumer;pageEventSupplier; kStream
spring.cloud.stream.kafka.streams.binder.configuration.commit.interval.ms=1000
```

Lecture du topic `T7` (clé = page, valeur = nombre d'événements) :

```powershell
docker exec -it broker kafka-console-consumer --bootstrap-server broker:9092 --topic T7 --property print.key=true --property print.value=true --property key.deserializer=org.apache.kafka.common.serialization.StringDeserializer --property value.deserializer=org.apache.kafka.common.serialization.LongDeserializer
```

![Résultats Kafka Streams sur T7](screenshots/04-kafka-streams-t7.png)

## 7. Analytics temps réel (SSE)

L'endpoint `/analytics` interroge le store `count-store` avec `InteractiveQueryService` et renvoie chaque seconde, en Server-Sent Events, le nombre d'événements par page sur les 5 dernières secondes :

```powershell
curl.exe -N http://localhost:8080/analytics
```

![Flux SSE analytics](screenshots/06-analytics-sse.png)

## 8. Dashboard web

La page `static/index.html` ouvre une connexion `EventSource` sur `/analytics` et trace les compteurs en direct avec Smoothie Charts : `P1` en vert, `P2` en rouge.

![Dashboard temps réel](screenshots/05-dashboard.png)

## Références

- Cours : <https://www.youtube.com/watch?v=6O5dQi3l-hU>
- TP pratique : <https://www.youtube.com/watch?v=8uY7JE_X_Fw>
- Code de référence : <https://github.com/mohamedYoussfi/event-driven-kafka-spring-cloud-stream>

## Conclusion

Cette activité a permis de mettre en place une chaîne événementielle complète avec Kafka : production d'événements par une API REST et par un supplier, consommation avec Spring Cloud Stream, traitement en temps réel avec Kafka Streams (agrégation par fenêtre de temps) et restitution des résultats en direct dans une page web grâce aux Server-Sent Events.
