

## Ambiente
* Android Studio: IDE 
* Android SDK: software para desenvolver aplicações no Android. Contém ferramentas essenciais, como: emulador, pacotes, API's e etc.


## Mãos a obra!

### 1- Criar projeto no Android Studio.

### 2- Instalar Git

  Git é um sistema de controle de versão de arquivos. Através deles podemos desenvolver projetos na qual diversas pessoas podem contribuir simultaneamente no mesmo, editando e criando novos arquivos e permitindo que os mesmos possam existir sem o risco de suas alterações serem sobrescritas.
PS. As vezes dá conflito :disappointed: 

*Windows:*      
[Download Git Bash](https://git-scm.com/download/win)   

*Linux:*      
No terminal:      
`sudo apt-get update`        
`sudo apt-get install git`      

### 3- Versionar o projeto no GitHub:
* Criar um novo repositório no GitHub
* Entrar na pasta do projeto através do Git Bash(Windows) ou terminal(Linux)
* (Opcional) Substituir seu .gitignore por um gerado via gitignore.io;                                                          
  Inserir TAGS: Android; Gradle; Windows; Linux; OSX;
* Executar os seguintes comandos:


  `git init`      
  `git config user.name "Seu nome aqui"`     
  `git config user.email seuemail@aqui.com`     
  `git add .`     
  `git commit -m "Commit inicial"`     
  `git remote add origin [link do repositório dado pelo github]`     
  `git push -u origin master`      


## Estrutura de um projeto:
* **app**: Módulo do projeto;
* **build.gradle** Arquivo de configuração do Gradle;
* **local.properties** Configurações locais do projeto.

 ## Arquivos do módulo App:
* https://drive.google.com/open?id=0BxgGgf2nAVqObTREV19zX0otWXM
* **Classe R**: Contém constantes do projeto
