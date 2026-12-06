# Chef-Mind

Chef-Mind is an AI-powered recipe management application built with Java and Spring Boot. It allows users to manage ingredients and discover new recipes based on the ingredients they already have.

The application integrates with Ollama to generate AI-powered recipe suggestions, combining traditional recipe management with local AI model capabilities.

## Features

- **Authentication & Authorization:** Secure authentication and role-based authorization using Spring Security and JWT.
- **Ingredient Management:** Create, retrieve, update, and manage ingredients.
- **Ingredient Categories:** Organize ingredients by their respective categories.
- **Recipe Management:** Create and manage recipes with their associated ingredients.
- **AI-Powered Recipe Generation:** Generate recipe suggestions based on available ingredients using Ollama.
- **Recipe Ingredients:** Define ingredient requirements and quantities for each recipe.
- **RESTful API:** Structured REST endpoints for application operations.
- **Input Validation:** Validate incoming requests using Jakarta Bean Validation.

## Tech Stack

- **Language:** Java 21
- **Framework:** Spring Boot 4.0.2
- **Security:** Spring Security, JWT
- **Database:** PostgreSQL
- **ORM:** Spring Data JPA, Hibernate
- **Object Mapping:** MapStruct
- **AI Integration:** Ollama
- **Build Tool:** Maven
- **Code Quality:** Checkstyle

## Architecture

The application follows a layered architecture to maintain separation of concerns, modularity, and maintainability.

Main architectural components:

- **Controller Layer:** Handles incoming HTTP requests and returns API responses.
- **Service Layer:** Contains business logic and application operations.
- **Repository Layer:** Manages database operations through Spring Data JPA.
- **DTO Layer:** Handles data transfer between the API and application layers.
- **Mapper Layer:** Uses MapStruct for object mapping between entities and DTOs.
- **Entity Layer:** Represents database entities and their relationships.

## AI Integration

The application integrates with Ollama to generate AI-powered recipe suggestions using locally running language models.

The AI integration allows users to:

- Provide available ingredients as input.
- Generate recipe suggestions based on the supplied ingredients.
- Receive structured recipe information through dedicated response DTOs.

This integration enables AI-powered recipe generation without relying on external cloud-based AI APIs.

## Database

The application uses PostgreSQL as its relational database management system.

- **Database:** PostgreSQL
- **Schema:** `chef_mind`
- **ORM:** Hibernate / Spring Data JPA

The database manages ingredient categories, ingredients, recipes, and their relationships.

## Getting Started

### Prerequisites

Make sure the following tools are installed:

- Java 21 or later
- PostgreSQL
- Maven
- Ollama (for AI-powered recipe generation)

### Installation

**1. Clone the repository**

```bash
git clone https://github.com/OgulcanOnder/chef-mind.git
```

**2. Navigate to the project directory**

```bash
cd chef-mind
```

**3. Configure application properties**

Configure the required application properties for:

- PostgreSQL connection URL
- Database username
- Database password
- JWT secret key
- Ollama endpoint and model configuration

**4. Run the application**

Using Maven Wrapper:

```bash
./mvnw spring-boot:run
```

On Windows:

```bash
mvnw.cmd spring-boot:run
```

## Project Status

The project is under active development. New features, improvements, and optimizations are continuously being implemented.
