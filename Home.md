Bem vindo a wiki do nosso APP jornal!

### Construindo um novo APP

* Abra o terminal e digite o código abaixo, para criar um novo APP `$ rails new jornal -d postgresql`
### Configurações do SGBD
* Edite o arquivo config/database.yml:
     * username: unipe
     * password: unipe
     * host: localhost
     * port: 5432
* No terminal execute o comando:
     * `$ rails db:create`
* 
* Acessando Conteúdo Estático `$ rails generate controller paginas_estaticas`
* Na pasta: app/view/paginas_estaticas, crie o arquivo: index.html.erb
* No arquivo insira o seguinte conteúdo: 
```
   <h1>Olá Rails<h1>
   <%= @nome %>
```
###  Crie uma action no controller

* No arquivo: app/controller/paginas_estaticas_controller.rb
* Insira o seguinte conteúdo:
    ```
    def index               
        @nome = "seu nome"
    end

### crie uma rota para a action

* Insira o conteúdo seguinte no arquivo: config/routes.rb
` root to: "paginas_estaticas#index" `

### Versionando nosso APP
* `git init`
* `git add -A`
* `git commit -m "olá rails"`

### No navegador

* [Sua conta do GitHub](https://github.com/new)
* `git remote add origin git@github.com:seuUsuario/jornal.git`
* `git push -u origin master`

### Estilizando nosso APP
Acesse o Repositório do [Bootstrap-sass](https://github.com/twbs/bootstrap-sass)

* No arquivo gemfile adicione:
* `gem 'bootstrap-sass', '~> 3.3.6'`
* Baixe a Gem: `bundle install`
* Altere o arquivo app/assets/stylesheets/application.css para application.scss e adicione: 
    ```@import "bootstrap-sprockets";
       @import "bootstrap";
       body { padding-top: 100px; }
       footer { margin-top: 100px; }
       table, td, th { vertical-align: middle !important; border: none !important; }
       th { border-bottom: 1px solid #DDD !important; }```
* Insira no arquivo app/assets/javascripts/application.js
`//= require bootstrap-sprockets` 

### Modifique o Template

* Edite o arquivo app/views/layouts/application.html.erb
* Iserir o código abaixo, logo após a Tag `<body>`
```
<div class="navbar navbar-default navbar-fixed-top">
  <div class="navbar-inner">
    <div class="container">
      <ul class="nav navbar-nav">
        <li><a href="/">Início</a></li>
        <li><a href="/noticias">Notícias</a></li>
      </ul>
    </div>
  </div>
</div>
```
* Substitua a Tag `<%= yield %>` por: 
```
<div class="container">
    <%= yield %>
</div>
```
* Iserir o código abaixo, acima da Tag `</body>`
```
<footer>
  <div class="container">
    UNIPE 2017
  </div>
</footer>
```

### Testando o Scaffold

Como o Rails gera os artefatos (Models - Cotrollers - Views) automaticamente

* Acesse o repositório 





