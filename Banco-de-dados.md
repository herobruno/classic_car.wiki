***

# Modelo Relacional
![image](https://github.com/herobruno/classic_car/assets/125412241/cfac24a3-2896-4841-aa29-c29259fd7580)





***


# ARQUIVO DB.JS
# Conexão com o banco de dados utilizando o sequelize


const Sequelize = require('sequelize');

const connection = new Sequelize('sistemadecadastro','root','02107512',{
    host: 'localhost',
    dialect: 'mysql',
});

module.exports = connection;


***

# ARQUIVO Users
# Criar tabelas no mysql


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
***
# ARQUIVO Carros.js
# Criar tabelas no mysql

const Carros = connection.define('Carros', {

  nome: {
    type: DataTypes.STRING,

    allowNull: false
  },

  marca: {

    type: DataTypes.STRING,

    allowNull: false

  },

  imagem: {

    type: DataTypes.TEXT, // Use o tipo TEXT para armazenar imagens mais longas

    allowNull: false,

  },

});


(async () => {

  await Carros.sync();

})();

module.exports = Carros;
***
# ARQUIVO Proposta.js
# Criar tabelas no mysql
const Proposta = connection.define('Proposta', {

  // Definição dos atributos do modelo Proposta
  id: {

    type: Sequelize.INTEGER,

    autoIncrement: true,

    allowNull: false,

    primaryKey: true,

  },
  nome: {

    type: Sequelize.STRING,

    allowNull: false,
  },

  email: {

    type: Sequelize.STRING,

    allowNull: false,

  },
  proposta: {

    type: Sequelize.TEXT,

  },

  createdAt: {

    type: Sequelize.DATE,

    allowNull: false,

    defaultValue: Sequelize.literal('CURRENT_TIMESTAMP'),

  },

  updatedAt: {

    type: Sequelize.DATE,

    allowNull: false,

    defaultValue: Sequelize.literal('CURRENT_TIMESTAMP'),

  },
})



module.exports = Proposta;