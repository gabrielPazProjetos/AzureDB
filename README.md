--- Desafio DIO: Configurando uma Instância de Banco de Dados na Azure
-- Sobre o Projeto
Este repositório foi criado como parte do desafio prático da DIO, com o objetivo de aplicar os conhecimentos adquiridos sobre computação em nuvem utilizando a plataforma Microsoft Azure. 
A proposta é configurar uma instância de banco de dados SQL, realizar testes de conexão e documentar todo o processo de forma clara, objetiva e útil para consultas futuras.

--- Objetivos
- Explorar os serviços de banco de dados oferecidos pela Azure
- Criar uma instância funcional de SQL Database na nuvem
- Configurar regras de acesso e segurança de rede
- Testar a conexão com ferramentas externas como Azure Data Studio ou SSMS
- Documentar todas as etapas de forma estruturada no GitHub

--- Como eu configurei uma instância de banco de dados SQL na Azure
- Entrei na conta Azure
- Criei um grupo de recursos
No menu lateral, cliquei em "Grupos de recursos" e selecionei "Criar" e dei nome ao grupo . Depois disso, finalizei clicando em "Revisar + Criar" e confirmei com "Criar".
- Iniciei a criação do banco de dados SQL
Com o grupo de recursos pronto, fui até "Banco de Dados SQL" e cliquei em "Criar". Na aba de informações básicas, preenchi os seguintes campos os campos

--- Escolhi a camada de preço

-- Configurei a rede e as regras de acesso
Depois que o banco foi criado, fui até o servidor SQL e acessei a seção de "Configurações de rede" e habilitei algumas coisas para testes online.

-- Testei a conexão com o banco
Com tudo configurado, abri o Azure Data Studio e iniciei a conexão.
A conexão foi bem-sucedida e consegui visualizar o banco e até executei alguns comandos SQL simples, como CREATE TABLE e SELECT.
Em seguida, desativei o acesso público para evitar exposição desnecessária e excluí os recursos criados.
