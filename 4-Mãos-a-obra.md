### Criando uma Activity
Para criar uma activity, são necessários 3 passos:

1.  Criar um layout xml na pasta res/layout;
1.  Criar código fonte Java dentro do diretório src/main/java e linkar com seu xml;
1.  Declarar sua activity no AndroidManifest.xml no android manifest;

***

### Ciclo de vida das activities

![](https://dariomungoi.files.wordpress.com/2015/01/basic-lifecycle.png)

Estamos criando nossos itens, mas eles so aparecem quando eu reabro a aplicação, qual o problema?
É o ciclo de vida da sua activity! Para sempre atualizar sua tela depois que voltar de uma activity qualquer devemos colocar o get do database no OnResume.

***


### Ações de clique
Para acionarmos uma ação de clique de uma view, devemos utilizar um **Listener** específico pra cada ação. Existem 2 opções básicas de clique:

**onClick:**     
![onClick](https://uploaddeimagens.com.br/images/001/154/717/original/Captura_de_Tela_2017-10-30_a%CC%80s_16.09.54.png?1509387290) 
                                                  
**onLongClick:**                                                                 
![onLongClick](https://uploaddeimagens.com.br/images/001/154/720/original/Captura_de_Tela_2017-10-30_a%CC%80s_16.13.14.png?1509387409)

***

**RecyclerView vs ListView**                                                        
ListView é uma API de implementação de listas que já está depreciada. Com ela todos os itens de uma lista são carregados e mostrados ao mesmo tempo. O que acaba sobrecarregando a aplicação dependendo do tamanho da lista e de seus itens.
RecyclerView é a "nova" API nativa que carrega um número de itens pré-definidos. Somente os itens que estão na tela são carregados e os demais são carregados de acordo com o scroll do usuário.                              
![vs](https://cdn-images-1.medium.com/max/700/1*yVuye_4Sx2Y24pVOp0By5A.png)

***

### Adapter
É a classe responsável pelo controle de cada um dos itens da lista. Recebe uma lista de objetos, percorre cada um dos objetos inflando o layout definido e preenchendo os campos e por fim coloca cada item na lista.    
![adapter](https://lh5.googleusercontent.com/8eOnPtgaRivkxyym0VvKkl5ljkup-hhPsvuewN9oc-Jm9E7QZouKrw2HBF7_S4oTZZzpUvhneAy7Lc0=w1441-h888-rw)

### Estruturação do App
Para uma melhor organização e visualização do app, utilizaremos o padrão MVC (Model, View, Controller) que separa a aplicação em 3 camadas:
* Modelo: É a camada que cuida das nossas entidades, o modelo do negócio.
* View: São as telas da aplicação
* Controller: Toda a regra de negócio, básicamente é o controle das nossas views e modelos.

![](https://upload.wikimedia.org/wikipedia/commons/thumb/a/a0/MVC-Process.svg/1200px-MVC-Process.svg.png)

### Aplicando material design

Vamos embelezar um pouco nossa aplicação, até porque ninguém usaria ela desse jeito, certo?
O google disponibiliza uma documentação fantástica sobre UI/UX e seguiremos ela.

Link: https://material.io/guidelines/material-design/introduction.html

***

### Escolhendo o tema da aplicação
Primeiro vamos escolher as cores da nossa aplicação, as cores primárias. Para facilitar vamos utilizar uma ferramenta que já utiliza a palleta de cores da google.
Ps. Fiquem livres pra escolherem outras cores.

Link: https://www.materialpalette.com/

### Cards
Para utilizar card na sua aplicação basta instanciar a biblioteca na sua lista de dependências. Lembrando que essa não é uma lib de terceiros, essa é uma lib da própria google.

`compile 'com.android.support:cardview-v7:21.0.+'`

Link útil: https://developer.android.com/training/material/lists-cards.html?hl=pt-br
