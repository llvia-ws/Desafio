PROJETO - CONSULTA DE PERSONAGENS DRAGON BALL

1. Abra a pasta do projeto no VS Code.
2. Abra o terminal na pasta do projeto.
3. Se necessário, instale as dependências com:
   npm install
4. Inicie o servidor com:
   npm start
5. Acesse no navegador:
   http://localhost:3000

Como funciona:
- Digite o nome de um personagem, por exemplo Goku, Vegeta ou Gohan.
- Clique em Buscar.
- O JavaScript faz uma requisição HTTP usando fetch().
- A API retorna os dados em JSON.
- Os personagens encontrados são exibidos na página.

Informações exibidas:
Nome, imagem, raça, gênero, Ki, Ki máximo, afiliação e descrição.

API utilizada:
https://dragonball-api.com/api/characters?name=
