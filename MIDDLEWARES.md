
***

arquivo userauth.JS, serve como autenticação através de uma lógica simples  e pode utilizar em rotas para impedir que usuários entrem 
### 

***


function userauth (req , res , next){

    if (req.session.user != undefined){
       next();


   }else{


      res.redirect("/cadastro");
    }
}

module.exports = userauth;
