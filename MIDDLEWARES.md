
***

### Arquivo Userauth.JS, serve como autenticação através de uma lógica simples  utilizado em algumas rotas para forças o usuário a fazer o login.


***


function userauth (req , res , next){

    if (req.session.user != undefined){
       next();


   }else{


      res.redirect("/cadastro");
    }
}

module.exports = userauth;


***

### Arquivo Adminauth.js, serve como autenticação através de uma lógica simples  separa admin de usuários comuns. 

const adminauth = (req, res, next) => {

  if (req.session.user && req.session.user.isAdmin === 1) {

    next(); // O usuário é um administrador, permitir acesso à rota

  } else {

    res.status(403).json({ error: 'Acesso não autorizado' }); // O usuário não é um administrador, retornar erro de acesso não autorizado

  }

};

module.exports = adminauth;




***