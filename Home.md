_Welcome to the bibliotecanostradamous wiki!_

# Wiki do Projeto Biblioteca Pública Nostradamous

Bem-vindo à Wiki do projeto **Biblioteca Pública Nostradamous**! Aqui você encontrará informações detalhadas sobre o sistema, incluindo como configurar, usar e contribuir para o projeto.

---

## Índice

1. [Visão Geral](#visão-geral)
2. [Instalação e Configuração](#instalação-e-configuração)
3. [Funcionalidades](#funcionalidades)
   - [Cadastro de Livros](#cadastro-de-livros)
   - [Cadastro de Usuários](#cadastro-de-usuários)
   - [Empréstimo de Livros](#empréstimo-de-livros)
   - [Devolução de Livros](#devolução-de-livros)
   - [Consultas](#consultas)
   - [Relatórios](#relatórios)
4. [Estrutura do Projeto](#estrutura-do-projeto)
5. [Banco de Dados](#banco-de-dados)
6. [Validações e Segurança](#validações-e-segurança)
7. [Fluxo do Programa] (#Fluxo-do-Programa)
8. [Contribuição](#contribuição)
9. [FAQ](#faq)
10. [Licença](#licença)

---

## Visão Geral

O **Biblioteca Pública Nostradamous** é um sistema de gerenciamento de biblioteca desenvolvido em Python, utilizando o banco de dados **TinyDB** para armazenamento de dados. O projeto foi criado para fins educacionais e demonstra como implementar funcionalidades básicas de uma biblioteca, como cadastro de livros e usuários, empréstimos, devoluções e geração de relatórios.

---

## Instalação e Configuração

### Pré-requisitos

- **Python 3.x**: O projeto foi desenvolvido em Python 3. Recomenda-se a versão mais recente.
- **TinyDB**: Biblioteca utilizada para armazenamento de dados em arquivos JSON.
- **Unidecode**: Biblioteca utilizada para normalização de textos.

### Passos para Instalação

1. Clone o repositório:

   ```bash
   git clone https://github.com/quietbytesilence/bibliotecanostradamous/.git
   cd bibliotecanostradamous
   ```

2. Instale as dependências:

   ```bash
   pip install requirements.txt
   ```

3. Execute o programa:

   ```bash
   python nostradamous.py
   ```

---

## Funcionalidades

### Cadastro de Livros

Permite cadastrar livros com as seguintes informações:
- Título
- Autor
- Ano de publicação
- Número de cópias disponíveis
- ISBN

### Cadastro de Usuários

Permite cadastrar usuários com as seguintes informações:
- Nome completo
- CPF
- Contato
- Endereço (CEP, rua, número da casa)

### Empréstimo de Livros

- Verifica a disponibilidade do livro.
- Atualiza o número de cópias disponíveis.
- Registra o empréstimo no banco de dados.

### Devolução de Livros

- Registra a devolução do livro.
- Atualiza o número de cópias disponíveis.
- Calcula multas em caso de atraso.

### Consultas

- **Consultar Livros**: Pesquise livros por título, autor, ISBN ou ano de publicação.
- **Consultar Usuários**: Consulte informações de usuários, incluindo livros emprestados e pendencias.

### Relatórios

- **Livros Disponíveis**: Lista todos os livros disponíveis na biblioteca.
- **Livros Emprestados**: Lista todos os livros emprestados e os usuários associados.
- **Usuários Cadastrados**: Lista todos os usuários cadastrados no sistema.

---

## Estrutura do Projeto

- **`nostradamous.py`**: Contém a lógica principal do sistema.
- **`functions.py`**: Contém funções auxiliares, como validações e formatações.
- **Banco de Dados**:
  - `db-books.json`: Armazena os dados dos livros.
  - `db-users.json`: Armazena os dados dos usuários.
  - `db-movimentacoes.json`: Armazena os registros de empréstimos e devoluções.

---

## Banco de Dados

O sistema utiliza o **TinyDB**, um banco de dados leve e simples, que armazena os dados em arquivos JSON. Cada tabela é representada por um arquivo JSON:

- **`db-books.json`**: Armazena os livros cadastrados.
- **`db-users.json`**: Armazena os usuários cadastrados.
- **`db-movimentacoes.json`**: Armazena os registros de empréstimos e devoluções.

---

## Validações e Segurança

O sistema inclui várias validações para garantir a integridade dos dados:
- **Validação de CPF**: Verifica se o CPF é válido.
- **Validação de ISBN**: Verifica se o ISBN é válido.
- **Validação de CEP**: Verifica se o CEP é válido.

---

## Fluxo do Programa

O fluxo do programa **Biblioteca Pública Nostradamous** é projetado para ser intuitivo e fácil de usar. Abaixo está uma visão geral do fluxo de trabalho do sistema:

### 1. **Inicialização**
   - Ao executar o programa (`python nostradamous.py`), o sistema carrega os bancos de dados (`db-books.json`, `db-users.json`, `db-movimentacoes.json`) se existirem, ou cria novos arquivos caso não existam.
   - O menu principal é exibido, oferecendo as seguintes opções:
     ```
     [0] - Sair
     [1] - Cadastrar Livro
     [2] - Cadastrar Usuário
     [3] - Emprestar Livro
     [4] - Devolver Livro
     [5] - Gerar Relatório
     [6] - Consultar
     ```

### 2. **Cadastro de Livros**
   - O usuário seleciona a opção **1 - Cadastrar Livro**.
   - O sistema solicita informações como título, autor, ano de publicação, número de cópias e ISBN.
   - O livro é validado (ISBN) e, se válido, é adicionado ao banco de dados (`db-books.json`).

### 3. **Cadastro de Usuários**
   - O usuário seleciona a opção **2 - Cadastrar Usuário**.
   - O sistema solicita informações como nome, CPF, contato, CEP, rua e número da casa.
   - O CPF e CEP são validados, e, se válidos, o usuário é adicionado ao banco de dados (`db-users.json`).

### 4. **Empréstimo de Livros**
   - O usuário seleciona a opção **3 - Emprestar Livro**.
   - O sistema solicita o CPF do usuário e o ISBN do livro.
   - O sistema verifica:
     - Se o usuário está cadastrado.
     - Se o livro está disponível (cópias > 0).
   - Se tudo estiver correto, o empréstimo é registrado no banco de dados (`db-movimentacoes.json`), e o número de cópias disponíveis é atualizado.

### 5. **Devolução de Livros**
   - O usuário seleciona a opção **4 - Devolver Livro**.
   - O sistema solicita o CPF do usuário e o ISBN do livro.
   - O sistema verifica:
     - Se o livro foi realmente emprestado ao usuário.
     - Se há atraso na devolução (calcula multa, se necessário).
   - A devolução é registrada, e o número de cópias disponíveis é atualizado.

### 6. **Geração de Relatórios**
   - O usuário seleciona a opção **5 - Gerar Relatório**.
   - O sistema exibe:
     - Lista de livros disponíveis.
     - Lista de livros emprestados.
     - Lista de usuários cadastrados.

### 7. **Consultas**
   - O usuário seleciona a opção **6 - Consultar**.
   - O sistema oferece subopções para consultar:
     - Livros por título, autor, ISBN ou ano de publicação.
     - Usuários por CPF, incluindo informações de empréstimos ativos e histórico.

### 8. **Finalização**
   - O usuário pode sair do sistema selecionando a opção **0 - Sair**.
   - Todos os dados são automaticamente salvos nos arquivos JSON correspondentes.

---

### Fluxograma Simplificado

1. **Início** → Menu Principal → Escolha uma opção:
   - Cadastrar Livro → Validação → Salvar no Banco de Dados.
   - Cadastrar Usuário → Validação → Salvar no Banco de Dados.
   - Emprestar Livro → Verificar Disponibilidade → Registrar Empréstimo.
   - Devolver Livro → Verificar Empréstimo → Registrar Devolução (e multa, se necessário).
   - Gerar Relatório → Exibir Dados.
   - Consultar → Pesquisar Livros ou Usuários.
   - Sair → Salvar Dados e Encerrar Programa.

Este fluxo garante que o sistema seja fácil de usar e que todas as operações sejam realizadas de forma segura e eficiente.


## Contribuição

Contribuições são bem-vindas! Siga os passos abaixo para contribuir:

1. Faça um fork do repositório.
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`).
3. Commit suas alterações (`git commit -m 'Adicionando nova feature'`).
4. Faça push para a branch (`git push origin feature/nova-feature`).
5. Abra um Pull Request.

---

## FAQ

### 1. Como adicionar um novo livro?

Escolha a opção **1 - Cadastrar Livro** no menu principal e insira os dados solicitados.

### 2. Como consultar os livros emprestados?

Escolha a opção **5 - Gerar Relatório** no menu principal e visualize a lista de livros emprestados.

### 3. O que acontece se um livro for devolvido com atraso?

O sistema calcula uma multa com base no número de dias de atraso e informa o valor ao usuário.

---

## Licença

Este projeto está licenciado sob a licença MIT. Consulte o arquivo [LICENSE](https://github.com/quietbytesilence/bibliotecanostradamous/blob/main/LICENSE) para mais detalhes.


