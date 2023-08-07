## Princípios de Design e Arquitetura:

Durante o desenvolvimento do AlugaCar, aplicamos os princípios **SOLID**, que são fundamentais para a criação de software robusto e escalável. Utilizei referências da Clean Architecture para estruturar o projeto de maneira coerente. Isso resultou em uma arquitetura onde cada componente possui responsabilidades claramente definidas, promovendo a coesão e a legibilidade do código. Alguns **Design Patterns** foram adotados, como **Factory**, **Repository**, **Singleton** e **Data Transfer Object**, aprimorando a reutilização de unidades e organização do código.
## Estrutura do Projeto:
```
alugaCar/
|-- src/
|   | — database/migrations
|   |-- modules/
|   |   |-- accounts/
|   |   |   |-- entities/
|   |   |   | -- factories/
|   |   |   | -- repositories/
|   |   |   |-- usecases/
|   |   |-- cars/
|   |   |   |-- entities/
|   |   |   | -- factories/
|   |   |   | -- repositories/
|   |   |   |-- usecases/
|   |-- routes/
|   |-- shared/
|   |   |-- container/
|   |-- server.ts/
|-- .dockerignore
|-- .eslintrc.json
|-- .gitignore
|-- docker-compose.yml
|-- package-lock.json
|-- package.json
|-- prettier.config.js
|-- Dockerfile
|-- tsconfig.json 
```