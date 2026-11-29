# Exp-04-Spring-Boot-with-REST-API-and-Hibernate-Integration

## AIM:
To develop a Spring Boot application to store and retrieve data from a Movies database using Object Relational Mapping (ORM) with Hibernate and expose it via REST APIs.

## ALGORITHM:
Create Spring Boot project with dependencies:

Spring Web

Spring Data JPA

H2 or MySQL Database

Configure application.properties with DB connection and JPA settings.

Create Movie entity with fields like id, title, genre, rating, and year.

Create MovieRepository interface extending JpaRepository.

Create MovieController to define REST endpoints for CRUD operations:

GET /movies

GET /movies/{id}

POST /movies

PUT /movies/{id}

DELETE /movies/{id}


## PROGRAM CODE (Main Files):
### application.properties
```
spring.application.name=Movie

spring.datasource.url=jdbc:h2:mem:moviedb
spring.datasource.driverClassName=org.h2.Driver
spring.datasource.username=user
spring.datasource.password=1234

spring.jpa.hibernate.ddl-auto=update

spring.h2.console.enabled=true

```
### Movie.java
```java
package com.example.Movie.Entity;

import jakarta.persistence.Entity;
import jakarta.persistence.Id;

@Entity
public class Movie {
    @Id
    private int id;
    private String movieName;
    private String director;
    private String genre;

    public int getId() {
        return id;
    }   

    public void setId(int id) {
        this.id = id;
    }

    public String getMovieName() {
        return movieName;
    }

    public void setMovieName(String movieName) {
        this.movieName = movieName;
    }

    public String getDirector() {
        return director;
    }

    public void setDirector(String director) {
        this.director = director;
    }

    public String getGenre() {
        return genre;
    }

    public void setGenre(String genre) {
        this.genre = genre;
    }
}

```
### MovieRepository.java
```java
package com.example.Movie.Repository;

import org.springframework.data.jpa.repository.JpaRepository;

import com.example.Movie.Entity.Movie;

public interface MovieRepository extends JpaRepository<Movie, Integer> { 

}

```
### MovieController.java
```java
package com.example.Movie.Controller;

import java.util.List;

import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;

import com.example.Movie.Entity.Movie;
import com.example.Movie.Service.MovieService;

@RestController
@RequestMapping("/movie")
public class MovieController {
    MovieService movieService;

    MovieController(MovieService movieService) {
        this.movieService = movieService;
    }

    @PostMapping("/add")
    public Movie addMovie(@RequestBody Movie movie) {
        return movieService.addMovie(movie);
    }

    @GetMapping("/get")
    public List<Movie> getMovies() {
        return movieService.getMovies();
    }

    @PutMapping("/update")
    public Movie updateMovie(@RequestBody Movie movie) {
        return movieService.updateMovie(movie);
    }

    @DeleteMapping("/delete")
    public String deleteMovie(@RequestBody Movie movie) {
        return movieService.deleteMovie(movie);
    }
}

```

### MovieService.java
```java
package com.example.Movie.Service;

import java.util.List;

import org.springframework.stereotype.Service;

import com.example.Movie.Entity.Movie;
import com.example.Movie.Repository.MovieRepository;

@Service
public class MovieService {
    MovieRepository movieRepository;

    MovieService(MovieRepository movieRepository) {
        this.movieRepository = movieRepository;
    }

    public Movie addMovie(Movie movie) {
        return movieRepository.save(movie);
    }

    public List<Movie> getMovies(){ 
        return movieRepository.findAll(); }

    public Movie updateMovie(Movie movie) {
        return movieRepository.save(movie);
    }

    public String deleteMovie(Movie movie) {
        movieRepository.delete(movie);
        return "Movie Deleted Successfully";
    }
}

```
### MovieApplication.java
```java
package com.example.Movie;

import org.springframework.boot.SpringApplication;
import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class MovieApplication {

	public static void main(String[] args) {
		SpringApplication.run(MovieApplication.class, args);
	}

}

```
## OUTPUT :

#### POST 
<img width="959" height="466" alt="image" src="https://github.com/user-attachments/assets/e0eb0bcf-c59e-451c-b8ab-c66bb71cdc5f" />

#### GET 
<img width="959" height="497" alt="image" src="https://github.com/user-attachments/assets/f0b62bdf-a4af-489e-9854-dce2fbfe62e3" />

#### PUT 
<img width="959" height="508" alt="image" src="https://github.com/user-attachments/assets/0fb3e3b3-a931-497a-a88e-3ac1e50c9217" />

#### DELETE 
<img width="959" height="499" alt="image" src="https://github.com/user-attachments/assets/49e03b65-f677-41ba-8bd7-4172b3e96ff4" />

#### H2 DataBase
<img width="959" height="479" alt="image" src="https://github.com/user-attachments/assets/b8e6ec8d-2490-441d-80e3-c858dd084512" />

## Result
Thus the development of a Spring Boot application to store and retrieve data from a Movies database is completed successfully.
