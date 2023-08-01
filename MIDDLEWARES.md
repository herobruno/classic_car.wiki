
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


***