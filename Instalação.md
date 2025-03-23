### Pré-requisitos

- Docker  
- Node.js  
- Kotlin e Ktor  
- MariaDB (ou outro banco de dados SQL)  

### Passos

1. Clone o repositório:  
   ```sh
   git clone https://github.com/bibliophile-app/bibliophile.git
   cd bibliophile
   ```

2. Configure as variáveis de ambiente:
    
    No diretório raíz, crie um arquivo `.env` com o comando `cp .env.sample .env` e adicione as configurações necessárias, como credenciais do banco de dados.

3. Suba os containers Docker:
   ```sh
   docker-compose up -d
   ```

4. Instale as dependências do frontend:
   ```sh
   cd frontend
   npm install
   ```

5. Inicie o frontend:
   ```sh
   npm run dev
   ```

6. Em outro terminal, inicie o servidor backend:
   ```sh
   cd backend
   ./gradlew run
   ```

Agora, acesse `http://localhost:3000`no navegador para visualizar o projeto.
