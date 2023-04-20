// Criação dos objetos Carro
app.get('/', (req, res) => {
  res.render('index', { carro: carro1 });
});

app.get('/carro2', (req, res) => {
  res.render('index', { carro: carro2 });
});