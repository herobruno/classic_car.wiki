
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
  
const carro1 = new Carro('Porche', 'R$ 45.000', 'Rio de Janeiro', [' Um clássico em excelente estado de conservação. Esse modelo icônico é perfeito para os amantes de carros vintage. Com um design elegante e uma história rica, o Fusca é um verdadeiro símbolo de estilo e confiabilidade. Seu motor potente e sua dirigibilidade suave tornam cada viagem uma experiência única. Não perca a oportunidade de adquirir esse tesouro automobilístico.'], '../assets/carro3.png');


  
 
  module.exports = Carro;