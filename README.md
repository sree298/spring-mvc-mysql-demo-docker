# Spring MVC MySQL Docker Demo

## Steps to Run the Project

1. **Navigate to the project directory**

```bash
cd ~/spring-mvc-mysql-demo-docker
```
2. **Stop any running Docker containers**
```bash
docker-compose down
```
3. **Build the Maven project**

```bash
mvn clean package
```
4. **Start Docker Compose and build images**
```bash
docker-compose up --build
```
5. **Run Docker Compose in detached mode**
```bash
docker-compose up -d --build
```
6. **check the browser**
```bash
http://localhost:8085/spring-mvc-mysql-demo-docker
```
