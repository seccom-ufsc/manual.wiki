# Minicursos oferecidos e ministrantes 

* Introdução ao Linux : Evandro Chagas Ribeiro da Rosa e Lucas Cavalcante de Sousa
* Python : Tarcísio Eduardo Moreira Crocomo
* GIT : Marcos Schead dos Santos
* Javascript : Ranieri Schroeder Althoff
* Acessibilidade na web : Michelle Jacinto Frasson e Lahana da Silva Lameira

# Imagem ISO

Pra a execução dos minicursos foi desenvolvido uma Imagem ISO com todas as ferramentas necessárias, com exceção do minicurso de Acessibilidade na web que sera tratado posteriormente.
A ISO foi desenvolvida utilizando a ferramenta [Archiso](https://wiki.archlinux.org/index.php/archiso)

# Especificações gerais da ISO

* Distribuição Arch LInux
* Desktop Environment Xfce
* Login manager SLiM
* Navegadores disponível
    * Firefox
    * Google Chrome
* Editores de texto disponível
    * Vim
    * Gedit
    * Sublime Text

## Levantamento das ferramentas

Pra o levantamento das ferramenta utilizadas em cada minicurso houve um contato informal por mensagem instantânea com cada ministrante, como maioria utilizava Arch Linux foi fácil identificar os pacotes necessários, e para os demais, como nenhum minicurso precisou de uma grande ferramenta, não houve nenhuma complicação.

Pacotes Requeridos para cada minicurso
* Python
    * python
* Git
    * git
* Javascript
    * nodejs
    * nvm - GitHub [lukechilds/zsh-nvm](https://github.com/lukechilds/zsh-nvm)
* React ~~que não aconteceu~~
   * nodejs
   * npm

Conteúdo referentes ao contato inicial com os ministrantes não sera tratado aqui.

## Restrições da SeTIC

Para que a imagem posa ser colocado no servido temos as seguintes restrições:
* Não deve ser possível ter acesso root na ISO;
* As unidades armazenamento secundária dos computadores não podem ser montadas.   

## Criação da imagem

## Colocando a imagem na rede

### Problema de computabilidade

# Certificados 