***

# Modelo Relacional
![image](https://github.com/herobruno/classic_car/assets/125412241/49643e7d-4579-4ab5-9d4c-182ef15ede1d)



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