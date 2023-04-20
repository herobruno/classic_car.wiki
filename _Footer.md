
***

# ARQUIVO PRINCIPAL INDEX.JS

***



## Configurando a sessão do usuário
app.use(session({

  cookie: { maxAge: 10000000000000000000 }, 

  secret: 'mySecret',

  resave: false,

  saveUninitialized: true

}));

## Configurando o template engine EJS e a pasta de arquivos estáticos
app.set('view engine', 'ejs');

app.use(express.static('public'));

# Configurando o body-parser para receber dados do formulário via POST
app.use(bodyParser.urlencoded({ extended: false }));

app.use(bodyParser.json());

]}
# CRIAÇÃO DE OBJETOS PEGADOS DO POO PARA UTILIZAR NA INDEX [EJS]

app.get('/', (req, res) => {
  res.render('index', { carro: carro1 });
});


app.get('/carro2', (req, res) => {
  res.render('index', { carro: carro2 });
});
# ROTAS
## ROTA PRINCIPAL
app.get("/", (req, res) => {

  res.render("index");
});
## ROTA DO CADASTRO PASSANDO PREVENÇÃO DE ERRO
app.get('/cadastro', (req, res) => {

res.render('cadastro', { error Message: null });
});
##  ROTA DE CADASTRO DE USUÁRIO

app.get("/cadastro", (req, res) => {

  res.render("cadastro.ejs");
});
## ROTA DA LOJA DISPONÍVEL APENAS COM AUTENTICAÇÃO           

app.get("/store", userauth, (req, res) => {

  res.render("store.ejs");
});
## ROTA JUNTAMENTE COM LÓGICA PARA  DEFINIR SE USUÁRIO VAI LOGAR OU CADASTRAR.

app.post('/processar', async (req, res) => {



# DEFINIÇÃO DA INSTANCIA DO SERVER + VERIFICAÇÃO DO BANCO DE DADOS

app.listen(3000, () => {

  console.log('Servidor rodando!');
});


//Database
connection
    .authenticate()

    .then(() => {
        console.log("Conexão feita com o banco de dados!")
    })





