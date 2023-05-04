***

# Modelo Relacional
![image](https://user-images.githubusercontent.com/125412241/236077248-cd6161b5-e7c0-4ce8-96e0-1087d822e022.png)

***


# ARQUIVO DB.JS
# Conexão com o banco de dados utilizando o sequelize

***
const Sequelize = require('sequelize');

const connection = new Sequelize('sistemadecadastro','root','02107512',{
    host: 'localhost',
    dialect: 'mysql',
});

module.exports = connection;


***

# ARQUIVO CADASTRO.JS
# Criar tabelas no mysql

***
const db = require("./db");

// Importa a biblioteca Sequelize
const Sequelize = require("sequelize");

// Define o modelo da tabela 'Users'
const cadastro = db.define('Users', {

id: {
type: Sequelize.INTEGER,

autoIncrement: true,

allowNull: false,

primaryKey: true,

},
email: {

type: Sequelize.STRING,

allowNull: false,

},
password: {

type: Sequelize.STRING,

allowNull: false,
}

});