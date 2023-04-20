
***



# Onde define os carros para utilizar nas funcionalidade e templates

***




class Carro {

  constructor(marca, preco, localizacao, descricao, imagem) {

    this.marca = marca;
    this.preco = preco;
    this.localizacao = localizacao;
    this.descricao = descricao;
    this.imagem = imagem;
  }

  
  getMarca() {
    return this.marca;
  }

  getPreco() {
    return this.preco;
  }

  getLocalizacao() {
    return this.localizacao;
  }

  getDescricao() {
    return this.descricao;
  }

  getImagem() {
    return this.imagem;
  }
}
  
const carro1 = new Carro('Fusca', 'R$ 45.000', 'Rio de Janeiro', ['Um clássico em excelente estado de conservação.'], '../assets/carro3.png');

const carro2 = new Carro('Chevette', 'R$ 65.433', 'Santiago', ['Sed facilisis nisi ac dolor gravida consequat.'], '../assets/carro1.webp');
  
 
  module.exports = Carro;