## Dependências de produção

* `passport` -> biblioteca que implementa um _middleware_ de autenticação
* `passport-jwt` -> estratégia de autenticação [JWT](https://jwt.io/)
* `passport-local` -> estratégia de autenticação Local
* `@nestjs/passport` -> biblioteca de arquivos auxiliares do NestJS para uso da biblioteca passport
* `@nestjs/jwt` -> biblioteca de arquivos auxiliares do NestJS para uso do JWT
* `bcrypt` -> biblioteca de criptografia de senhas


Comando para instalar tudo ao mesmo tempo:
```
npm i @nestjs/passport @nestjs/jwt bcrypt passport passport-jwt passport-local
```

## Dependências de desenvolvimento

As bibliotecas abaixo auxiliam no fornecimento de tipagem de dados para auxiliar o IDE.

* `@types/passport-jwt`
* `@types/passport-local`
* `@types/bcrypt`

Comando para instalar tudo ao mesmo tempo:
```
npm i -D @types/passport-jwt @types/passport-local @types/bcrypt
```

## Criação do módulo de autenticação

De modo a organizar os arquivos que irão compor o sistema de autenticação, faz-se necessário a criação de um módulo específico:

```
nest g module auth
```


## CRUD de usuários

Para que haja um sistema de autenticação, é necessário que se tenha usuários cadastrados no sistema. Para tanto, deve-se gerar um módulo para gerência dos usuários:

```
nest g resource auth/users --no-spec
```












