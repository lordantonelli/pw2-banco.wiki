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

### Entidade do banco de dados

```
import { BaseEntity } from '@shared/entities';
import { hashSync } from 'bcrypt';
import { BeforeInsert, Column, Entity } from 'typeorm';

@Entity()
export class User extends BaseEntity {
  @Column()
  name: string;

  @Column()
  email: string;

  @Column()
  password: string;

  @BeforeInsert()
  hashPassword() {
    this.password = hashSync(this.password, 10);
  }
}
```

### DTO de criação de usuários

```
import { IsEmail, IsString, Matches, MaxLength, MinLength } from 'class-validator';

export class CreateUserDto {
  @IsString()
  name: string;

  @IsEmail()
  email: string;

  @IsString()
  @MinLength(4)
  @MaxLength(20)
  @Matches(/((?=.*\d)|(?=.*\W+))(?![.\n])(?=.*[A-Z])(?=.*[a-z]).*$/, {
    message: 'password too weak',
  })
  password: string;
}
```

### DTO de criação de usuários

```
import { OmitType, PartialType } from '@nestjs/mapped-types';
import { CreateUserDto } from './create-user.dto';

export class UpdateUserDto extends PartialType(OmitType(CreateUserDto, ['password'] as const)) {}

```







