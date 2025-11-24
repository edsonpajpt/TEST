# Projeto Spring Boot - Demo API

Projeto minimal de exemplo com Spring Boot e um endpoint REST.

Como compilar:

```bash
mvn package
# Projeto Spring Boot - Demo API (Gradle)

Projeto minimal de exemplo com Spring Boot e um endpoint REST.

Como compilar e executar (com Gradle):

```bash
# Build
./gradlew clean build    # se houver wrapper
# ou
gradle clean build

# Executar
./gradlew bootRun
# ou
gradle bootRun
```

Gerar JAR e executar:

```bash
./gradlew clean build
java -jar build/libs/demo-0.0.1-SNAPSHOT.jar
```

Endpoints:

- `GET /api/hello` -> retorna `Olá, mundo!`
- `GET /api/echo?msg=texto` -> ecoa o parâmetro `msg`
