# Escreva no blog do FrevoOnRails

Essa Wiki page é para te dar instruções de como escrever um artigo e submetê-lo para postagem no blog do FrevoOnRails. Qualquer pessoa pode escrever um artigo pro blog cujo conteúdo seja Ruby ou Rails ou informativo sobre o grupo, como encontros ou _drinkups_.

## Escrevendo um artigo

* Faça o fork do projeto `frevo-on-rails.github.com` e clone esse projeto na sua máquina
* Entre no diretório do projeto e crie uma branch nova para conter seu artigo. Exemplo:

`git checkout -b meu-novo-post`

* Nessa nova branch escreva seu artigo. Instruções abaixo:

Os artigos no projeto são escritos em Markdown e ficam localizados no diretório `_posts` na raiz do projeto.

Na linha do comando você pode fazer:

`$ touch _posts/2013-05-20-titulo-do-post.markdown` - O nome do arquivo deve iniciar-se com a data em formato `YYYY-MM-DD` seguido do titulo do post.

## Header

Todo post deve ter um _header_ escrito em YML que especifica as meta informações do artigo a ser escrito:

```yml
---
layout: post
title:  Fazendo profiling de aplicações Rails
date:   2013-05-20 19:13:39
author: Rodrigo Alves Vieira
categories: posts
---
```

#### Os parâmetros que você deve escrever são: 

* `layout` - O layout HTML que o artigo vai usar. Sempre use `post` como no exemplo acima
* `title` - Título do artigo
* `date` - Data de publicação do artigo
* `author` - Seu nome
* `categories` - A categoria à qual o artigo pertence. Sempre use `posts`

## Exemplos de Código

Sendo esse um blog (principalmente) sobre desenvolvimento de Software, em algum momento você deve querer por exemplos de código no seu artigo, para fazê-lo, você deve usar a sintaxe do Pygments

Um bloco de código é escrito com três aspas inversas seguido do nome da linguagem do código. Exemplo:

\```ruby

puts "Olá mundo"

\```

## Submetendo seu artigo

Faça o push para seu repositório fork e a partir de sua branch nova faça um [Pull Request] para a branch `master` do repositório oficial site [frevo-on-rails/frevo-on-rails.github.com]

## Revisão e publicação

Se as coisas estiverem OK com seu Pull Request e artigo, suas alterações serão publicadas e seu post estará no blog!

[Pull Request]: https://help.github.com/articles/using-pull-requests
[frevo-on-rails/frevo-on-rails.github.com]: https://github.com/frevo-on-rails/frevo-on-rails.github.com/