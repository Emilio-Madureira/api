# API Escola

API REST em Spring Boot para gerenciamento de estudantes, professores, disciplinas e classificações.

## Interface web

Abra `index.html` ou acesse a GitHub Pages deste repositório. Informe a URL pública do backend no campo exibido na página.

Exemplo: `https://sua-api.onrender.com`

## Endpoints

- `GET, POST /api/estudantes`
- `GET, PUT, DELETE /api/estudantes/{id}`
- `GET, POST /api/professores`
- `GET, PUT, DELETE /api/professores/{id}`
- `GET, POST /api/disciplinas`
- `GET, PUT, DELETE /api/disciplinas/{id}`
- `GET, POST /api/classificacoes`
- `GET, PUT, DELETE /api/classificacoes/{id}`
- `GET /api/classificacoes/estudante/{estudanteId}`

## Variáveis de ambiente do backend

- `DB_URL`
- `DB_USERNAME`
- `DB_PASSWORD`

O backend precisa estar publicado em um serviço compatível com Spring Boot e conectado a um banco MySQL. GitHub Pages hospeda apenas a interface estática.
