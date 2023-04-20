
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

const Sequelize = require("sequelize");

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
}});
