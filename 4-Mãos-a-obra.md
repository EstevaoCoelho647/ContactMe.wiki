### Criando uma Activity
Para criar uma activity, são necessários 3 passos:

1.  Criar um layout xml na pasta res/layout;
1.  Criar código fonte Java dentro do diretório src/main/java e linkar com seu xml;
1.  Declarar sua activity no AndroidManifest.xml no android manifest;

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