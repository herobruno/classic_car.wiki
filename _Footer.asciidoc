----
**# ARQUIVO PRINCIPAL**
----

CONFIGURAÇÕES
// Configurando a sessão do usuário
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


CRIAÇÃO DE OBJETOS PEGADOS DO POO PARA UTILIZAR NA INDEX [EJS]
// Criação dos objetos Carro
app.get('/', (req, res) => {
  res.render('index', { carro: carro1 });
});


app.get('/carro2', (req, res) => {
  res.render('index', { carro: carro2 });
});
ROTA PRINCIPAL
// Rota inicial
app.get("/", (req, res) => {
  res.render("index");
});
ROTA DO CADASTRO PASSANDO PREVENÇÃO DE ERRO
app.get('/cadastro', (req, res) => {
  res.render('cadastro', { error Message: null });
});
 ROTA DE CADASTRO DE USUÁRIO
// Rota de cadastro de usuário
app.get("/cadastro", (req, res) => {
  res.render("cadastro.ejs");
});
 ROTA DA LOJA DISPONÍVEL APENAS COM AUTENTICAÇÃO           
// Rota da loja, acessível somente com autenticação do usuário
app.get("/store", userauth, (req, res) => {
  res.render("store.ejs");
});
ROTA JUNTAMENTE COM LÓGICA PARA  DEFINIR SE USUÁRIO VAI LOGAR OU CADASTRAR.
// Rota para processar o cadastro e login de usuários
app.post('/processar', async (req, res) => {


DEFINIÇÃO DA INST NCIA DO SERVER + VERIFICAÇÃO DO BANCO DE DADOS
//instância do servidor
app.listen(3000, () => {
  console.log('Servidor rodando!');
});


//Database
connection
    .authenticate()
    .then(() => {
        console.log("Conexão feita com o banco de dados!")
    })

LÓGICA E ROTA PARA PODER UTILIZAR CARROS DO POO EM UM INPUT DE BUSCA
//lógica para buscar um carro que está no poo.js
const carro1 = new Carro('Fusca', 'R$ 45.000', 'Rio de Janeiro', ['Um clássico em excelente estado de conservação.'], '../assets/carro3.png');
const carro2 = new Carro('Chevette', 'R$ 65.433', 'Santiago', ['Sed facilisis nisi ac dolor gravida consequat.'], '../assets/carro1.webp');




app.get('/info', (req, res) => {
  const searchTerm = req.query.searchTerm;
  let carroEncontrado = null;
  if (searchTerm && searchTerm.toLowerCase() === carro1.getMarca().toLowerCase()) {
    carroEncontrado = carro1;
  } else if (searchTerm && searchTerm.toLowerCase() === carro2.getMarca().toLowerCase()) {
    carroEncontrado = carro2;
  }
  if (carroEncontrado) {
    res.render('info.ejs', { carro: carroEncontrado, imagemUrl: carroEncontrado.getImagem() });
  } else {
    res.send('Car not found!');
  }});
ARQUIVO POO.JS
onde define os carros para utilizar nas funcionalidade e templates
class Carro {
  // Classe que representa um carro, com seus atributos e métodos
  constructor(marca, preço, localização, descrição, imagem) {
    // Método construtor, que recebe os atributos do carro e os atribui à instância
    this.marca = marca;
    this.preco = preco;
    this.localizacao = localizacao;
    this.descricao = descricao;
    this.imagem = imagem;
  }
  // Métodos getters para acessar os atributos do carro
  get Marca() {
    return this.marca;
  }
  getPreco() {
    return this.preco;
  }
  get Localização() {
    return this.localização;
  }
  getDescricao() {

