***

# Modelo Relacional
![image](https://github.com/herobruno/classic_car/assets/125412241/180bd29a-2214-4e90-b939-670dc8f4ace3)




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

# ARQUIVO Users
# Criar tabelas no mysql

***
const User = connection.define('User', {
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
  },
  createdAt: {

    type: Sequelize.DATE,

    allowNull: false,
  },
  updatedAt: {

    type: Sequelize.DATE,

    allowNull: false,
  },
});

// Defina a relação entre User e Profile

User.hasOne(Profile, { foreignKey: 'user_id' });

Profile.belongsTo(User, { foreignKey: 'user_id' });

module.exports = User;
***
# ARQUIVO Profile
# Criar tabelas no mysql

const Profile = connection.define('Profile', {

  nome_completo: {

    type: Sequelize.STRING,

    allowNull: false,
  },

  data_nasc: {

    type: Sequelize.DATEONLY,

    allowNull: false,

  },
  user_id: {

    type: Sequelize.INTEGER,

    allowNull: false,

    unique: true,

  },
});

module.exports = Profile;