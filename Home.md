
<div align="center">

  # Chirpy Jekyll Theme

Um tema Jekyll mínimo, responsivo e poderoso para apresentar escrita profissional.

</div>

![image](https://github.com/devops-wiki/rodrigoxavier.github.io/assets/85380530/3420a4da-311c-4460-a43a-59e99bdddb6f)


Ao instalar o tema Chirpy através do https://rubygems.org/gems/jekyll-theme-chirpy, o Jekyll só consegue ler arquivos nas pastas _data, _layouts, _includes, _sasse assets, bem como uma pequena parte das opções do _config.ymlarquivo da gem do tema. Se você já instalou esta jóia de tema, você pode usar o comando bundle info --path jekyll-theme-chirpypara localizar esses arquivos.

A equipe do Jekyll afirma que isso é para deixar a bola na quadra do usuário, mas também faz com que os usuários não consigam aproveitar a experiência pronta para uso ao usar temas ricos em recursos.

### Pré-requisitos

Antes de começar, siga as instruções no Jekyll https://jekyllrb.com/docs/installation/ Docs para concluir a instalação do ambiente básico. O Git https://git-scm.com/ também precisa ser instalado.

### Uso documentação

Por favor, veja a documentação https://github.com/cotes2020/jekyll-theme-chirpy#documentation do tema .

### Creating a New Site

> Etapa 1. Criando um novo site

Crie um novo repositório a partir do Chirpy Starter https://github.com/cotes2020/chirpy-starter/generate e nomeie-o <GH_USERNAME>.github.io, onde GH_USERNAMErepresenta seu nome de usuário do GitHub.

> Passo 2. Instalando Dependências

Antes de executar pela primeira vez, vá até o diretório raiz do seu site e instale as dependências da seguinte forma:

$ bundle

### Etapa 3.
 
Executando o Servidor Local
Execute o seguinte comando no diretório raiz do site:

$ bundle exec jekyll s

Ou execute com Docker:
```js
$ docker run -it --rm \
    --volume="$PWD:/srv/jekyll" \
    -p 4000:4000 jekyll/jekyll \
    jekyll serve
```

Depois de um tempo, navegue até o site em http://localhost:4000 .

### Documentação

Para obter mais detalhes sobre o uso, consulte o tutorial no site https://chirpy.cotes.page/ / wiki https://github.com/cotes2020/jekyll-theme-chirpy/wiki de demonstração . Observe que o tutorial é baseado na versão mais recente e os recursos da ramificação padrão geralmente estão à frente da documentação.
