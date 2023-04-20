**// Configurando a sessão do usuário**
app.use(session({

  cookie: { maxAge: 10000000000000000000 },
  secret: 'mySecret',
  resave: false,
  saveUninitialized: true

}));

// Configurando o template engine EJS e a pasta de arquivos estáticos
app.set('view engine', 'ejs');
app.use(express.static('public'));

// Configurando o body-parser para receber dados do formulário via POST
app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());

// Criação dos objetos Carro
app.get('/', (req, res) => {
  res.render('index', { carro: carro1 });
});

app.get('/carro2', (req, res) => {
  res.render('index', { carro: carro2 });
});
