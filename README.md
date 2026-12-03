# Biblioteca (Catalisa)
> 📘 Repositório de estudo · programa Catalisa · parte do meu caderno: [github.com/k3vinrich4rd](https://github.com/k3vinrich4rd)

## O que pratiquei aqui
- Exercício de fixação de Spring: API de livros (`LivrosModel`) em camadas
- Persistência com Spring Data JPA (`LivrosRepository`) em PostgreSQL
- Endpoints REST em `LivrosController`

## Stack
- Java 11 · Spring Boot 2.7.2 · Spring Data JPA · PostgreSQL · Lombok · Maven

## Como rodar
Suba um PostgreSQL em `localhost:5432` com o banco `biblioteca` (usuário e senha em `src/main/resources/application.properties`) e rode:
```bash
./mvnw spring-boot:run
```
Para os testes: `./mvnw test`.

## Por onde começar a ler
- [`src/main/java/Biblioteca/Catalisa/Biblioteca/controller/LivrosController.java`](src/main/java/Biblioteca/Catalisa/Biblioteca/controller/LivrosController.java) — endpoints
- [`src/main/java/Biblioteca/Catalisa/Biblioteca/service/LivrosService.java`](src/main/java/Biblioteca/Catalisa/Biblioteca/service/LivrosService.java) — regras
- [`src/main/java/Biblioteca/Catalisa/Biblioteca/model/LivrosModel.java`](src/main/java/Biblioteca/Catalisa/Biblioteca/model/LivrosModel.java) — entidade

## O que eu faria diferente hoje
- Validar toda entrada com Bean Validation (`@Valid` + mensagens claras) já nos DTOs.
- Centralizar erros com `@RestControllerAdvice` e um formato de resposta de erro padrão.
