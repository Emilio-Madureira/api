# API Escola

API REST em Spring Boot para gerenciamento de estudantes, professores, disciplinas e classificações.

## Interface web

Abra `index.html` ou acesse a GitHub Pages deste repositório. Para usar tudo localmente, inicie o backend e acesse `http://localhost:8080/`; o Spring Boot serve a página e a API pela mesma origem. `http://localhost/` usa a porta 80 do Apache local e não aponta para este projeto.

Se estiver usando a GitHub Pages ou abrindo o HTML diretamente, clique em **Localhost** para preencher `http://localhost:8080` e depois clique em **Conectar**. O backend local precisa estar em execução e conectado a um MySQL local, por padrão em `localhost:3306`.

Exemplo: `https://sua-api.up.railway.app`

Depois de publicar o backend, informe a URL pública dele no campo da interface.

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

## Publicar o backend no Railway

1. Crie um projeto no Railway e adicione um serviço MySQL.
2. Adicione este repositório como outro serviço. O `Dockerfile` da raiz será detectado automaticamente.
3. No serviço da API, configure as variáveis `MYSQLHOST`, `MYSQLPORT`, `MYSQLUSER`, `MYSQLPASSWORD` e `MYSQLDATABASE` para referenciar as variáveis do serviço MySQL. No Railway, use o seletor de variáveis para criar cada referência; o nome do serviço pode ser diferente de `MySQL`.
4. Gere um domínio público nas configurações de rede do serviço da API.
5. Abra a GitHub Pages e informe esse domínio no campo “URL pública da API”.

Também é possível configurar `DB_URL`, `DB_USERNAME` e `DB_PASSWORD`, que têm prioridade sobre as variáveis `MYSQL*`. O GitHub Pages hospeda apenas a interface estática; o backend e o banco precisam estar ativos no Railway.
