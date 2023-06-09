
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
# ROTAS GET
// Criação dos objetos Carro

app.get('/', (req, res) => {

  res.render('index', { carro: carro1 });

});

//Crianção de novos carros 

app.get('/adicionar-carro',  (req, res) => {

  res.render('createcarros.ejs');

});

// Rota da loja, acessível somente com autenticação do usuário

app.get("/store", userauth, (req, res) => {

  res.render("store.ejs");

});

// Rota de cadastro de usuário

app.get("/cadastro", (req, res) => {

  res.render("cadastro.ejs");

});

// Rota inicial

app.get("/", (req, res) => {

  res.render("index");

});

//Rota de login

app.get("/cadastro2", (req, res) => {

  res.render("cadastro2");

});

app.get("/", (req, res) => {

  if (req.session.user) {

    // Renderizar a página principal para usuários autenticados

    res.render("index", { user: req.session.user });

  } else {

    // Renderizar a página de login para usuários não autenticados

    res.render("cadastro");

  }

});
//Rota para  filtrar os carro no banco de dados por um imput de busca

app.get('/info', async (req, res) => {


//Rota para retornar carros cadastrados no POO e renderizar os atributos junto com o template

app.get('/carro-info', (req, res) => {


# ROTAS POST

//Rota post para cadastrar o usuario no banco de dados

app.post('/cadastrar', async (req, res) => {


//Rota para criar novos carros pelo adm e colocar no banco de dados

app.post('/carros',  upload.single('imagem'), async (req, res) => {


//Rota de login

app.post('/processar', async (req, res) => {

// Rota para receber os dados do formulário e salvar no banco de dados

app.post('/enviar-proposta', async (req, res) => {


//Database
connection
    .authenticate()

    .then(() => {
        console.log("Conexão feita com o banco de dados!")
    })





