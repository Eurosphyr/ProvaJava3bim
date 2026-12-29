# ProvaJava3bim — Screen Match full stack

Prova do 3º bimestre (disciplina Java): o **Screen Match** dos cursos da
Alura transformado em aplicação full stack — API REST em Spring Boot
(`server/`) e um front-end estático em HTML/CSS/JS (`client/`) que consome
essa API.

## Estrutura

```
ProvaJava3bim/
├── server/   # API Spring Boot (Java 17)
└── client/   # front estático (HTML/CSS/JS puro)
```

### server/

- Spring Boot 3.1 com `spring-boot-starter-web` + JPA + PostgreSQL.
- Modelo `Serie`/`Episodio` alimentado pela API do **OMDb** (o menu de console
  `Principal` continua no projeto); persistência via `SerieRepository` com
  consultas derivadas e `@Query` (top 5 por avaliação, episódios por trecho,
  top episódios por série etc.).
- `SerieController` expõe `GET /series` e `GET /series/top5` devolvendo
  `SerieDTO`; `CorsConfiguration` libera `http://127.0.0.1:5500`.
- `ConsultaChatGPT` usa a chave `OPENAI_APIKEY` do ambiente para traduzir
  texto (herança do curso, com o client OpenAI da biblioteca da Theokanning).
- Banco configurado por variáveis de ambiente: `DB_HOST`, `DB_NAME`,
  `DB_USER`, `DB_PASSWORD` (`application.properties`).

### client/

- Front do curso da Alura (créditos no README original de `client/`): páginas
  `index.html` (home) e `detalhes.html` (detalhes da série), com
  `scripts/getDados.js` fazendo `fetch` para `http://localhost:8080`.

## Como rodar

```bash
# server (requer PostgreSQL com as variáveis de ambiente DB_*)
cd server
./mvnw spring-boot:run

# client — abrir com um servidor estático (ex.: extensão Live Server
# do VS Code apontando para client/)
```

## Observações

- Os READMEs originais dos dois lados (READMEs da Alura) foram preservados
  em `server/README.md` e `client/README.md`.
- `SerieRepository` declara `obterTodasasSeries()`/`obterTop5Series()` como
  métodos sem anotação — estado em que o projeto foi deixado.