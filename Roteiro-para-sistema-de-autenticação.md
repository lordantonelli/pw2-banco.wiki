# Configurações gerais
### 1. Instalar as dependências de produção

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

### 2. Instalar as dependências de desenvolvimento

As bibliotecas abaixo auxiliam no fornecimento de tipagem de dados para auxiliar o IDE.

* `@types/passport-jwt`
* `@types/passport-local`
* `@types/bcrypt`

Comando para instalar tudo ao mesmo tempo:
```
npm i -D @types/passport-jwt @types/passport-local @types/bcrypt
```

# Preparar o módulo de autenticação

De modo a organizar os arquivos que irão compor o sistema de autenticação, faz-se necessário a criação de um módulo específico. Além disso, será necessário um _controller_ e um _service_ para tratar das questões de login do usuário.

```
nest g module auth
nest g controller auth
nest g service auth
```


# Funcionalidades de usuários

### 1. Criar a estrutura de arquivos para gerência (CRUD) de usuários

Para que haja um sistema de autenticação, é necessário que se tenha usuários cadastrados no sistema. Para tanto, deve-se gerar um módulo para gerência dos usuários:

```
$ nest g resource bank-branchs --no-spec
   ? What transport layer do you use? REST API
   ? Would you like to generate CRUD entry points? Yes
```

### 2. Entidade do banco de dados

Aqui serão incluídas todas as propriedades para caracterizar o usuário:
* Nome
* E-mail
* Senha

Além disso, como a senha *NUNCA* deve ser armazenada em texto plano, deve-se fornecer meios para criptografar o dado. Assim, a entidade deve possuir um método a ser invocado sempre que houver um novo evento de inserção na base de dados. 

A anotação `@BeforeInsert()` faz com o método associado a ela seja invocado antes dos dados serem persistidos. No caso desta entidade, o método irá fazer a criptografia por meio da função `hashSync` da biblioteca *bcrypt*. A função `hashSync` recebe dois parâmentros: a senha a ser criptografada e a quantidade de _salt_ a ser utilizado para compor a criptografia.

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

  @Column({ select: false })
  password: string;

  @BeforeInsert()
  hashPassword() {
    this.password = hashSync(this.password, 10);
  }
}
```

### 3. Incluir o uso do repositório no service

Para manipulação das operações de CRUD, será utilizado o padrão Repository. Para tanto, deve-se injetar o uso dessa dependência no construtor da classe de service. A injeção de dependência será feita por meio da anotação @InjectRepository() que recebe como parâmetro a entidade a ser manipulada.

```
constructor(@InjectRepository(User) private repository: Repository<User>) {}
```


### 4. Implementar as regras de validação do DTO do método de criação de registros

Na criação de novos registros de usuários serão solicitados os dados de "Nome", "E-mail" e "Senha" do usuário.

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

### 5. Implementar as regras de validação do DTO do método de edição de registros

Na edição de registros, não deve ser permitido a alteração de senha do usuário. Portanto, deve-se excluir este campo das informações solicitadas para criação. Isso será feito por meio da função `OmitType()` que permite remover propriedades de outros objetos DTOs.

```
import { OmitType, PartialType } from '@nestjs/mapped-types';
import { CreateUserDto } from './create-user.dto';

export class UpdateUserDto extends PartialType(OmitType(CreateUserDto, ['password'] as const)) {}

```

### 6. Implementando as funcionalidades de CRUD

O processo de implementação a respeito das funcionalidades do CRUD para o _service_ e _controller_ que possibilita o gerenciamento dos usuários são feitas de acordo com a seguinte documentação: [criando funcionalidade de CRUD](https://github.com/lordantonelli/pw2-banco/wiki/Roteiro-de-cria%C3%A7%C3%A3o-da-aplica%C3%A7%C3%A3o-para-banco#funcionalidade-de-ag%C3%AAncias-banc%C3%A1rias)

#### _Service_

```
import { RecordNotFoundException } from '@exceptions';
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { IPaginationOptions, paginate, Pagination } from 'nestjs-typeorm-paginate';
import { FindOptionsWhere, ILike, Repository } from 'typeorm';

import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { User } from './entities/user.entity';

@Injectable()
export class UsersService {
  constructor(@InjectRepository(User) private repository: Repository<User>) {}

  async create(createUserDto: CreateUserDto): Promise<User> {
    let user = this.repository.create(createUserDto);
    user = await this.repository.save(user);
    user.password = null;
    return user;
  }

  findAll(options: IPaginationOptions, search?: string): Promise<Pagination<User>> {
    const where: FindOptionsWhere<User> = {};
    if (search) {
      where.name = ILike(`%${search}%`);
    }

    return paginate<User>(this.repository, options, { where });
  }

  async findOne(id: number): Promise<User> {
    const bankBranch = await this.repository.findOneBy({ id });

    if (!bankBranch) {
      throw new RecordNotFoundException();
    }

    return bankBranch;
  }

  async findByEmail(email: string): Promise<User> {
    const bankBranch = await this.repository.findOneBy({ email });

    if (!bankBranch) {
      throw new RecordNotFoundException();
    }

    return bankBranch;
  }

  async update(id: number, updateUserDto: UpdateUserDto): Promise<User> {
    await this.repository.update(id, updateUserDto);
    const user = await this.repository.findOneBy({ id });
    if (!user) {
      throw new RecordNotFoundException();
    }

    return user;
  }

  async remove(id: number): Promise<boolean> {
    const user = await this.repository.delete(id);

    if (!user?.affected) {
      throw new RecordNotFoundException();
    }

    return true;
  }
}
```

#### _Controller_

```
import { Body, Controller, DefaultValuePipe, Delete, Get, Param, ParseIntPipe, Patch, Post, Query } from '@nestjs/common';

import { CreateUserDto } from './dto/create-user.dto';
import { UpdateUserDto } from './dto/update-user.dto';
import { UsersService } from './users.service';

@Controller('users')
export class UsersController {
  constructor(private readonly usersService: UsersService) {}

  @Post()
  create(@Body() createUserDto: CreateUserDto) {
    return this.usersService.create(createUserDto);
  }

  @Get()
  findAll(
    @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number = 1,
    @Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number = 10,
    @Query('search') search: string,
  ) {
    return this.usersService.findAll({ page, limit }, search);
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.findOne(+id);
  }

  @Patch(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() updateUserDto: UpdateUserDto) {
    return this.usersService.update(id, updateUserDto);
  }

  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.usersService.remove(id);
  }
}
```



# Funcionalidades de autenticação

Para a implementação das funcionalidades de autenticação, será necessário o emprego de guardiões ([documentação oficial](https://docs.nestjs.com/guards)). Os guardiões têm uma única responsabilidade que é determinar se uma solicitação será tratada pelo manipulador de rotas, dependendo de certas condições (como permissões, funções, ACLs etc.). 

### 1. Implementar o guardião local

O guardião que será responsável por verificar as credenciais do usuário antes de gerar o token JWT. Para tanto, vamos criar o arquivo `src/auth/guards/local-auth.guard.ts` com o seguinte código:

```
import { Injectable } from '@nestjs/common';
import { AuthGuard } from '@nestjs/passport';

@Injectable()
export class LocalAuthGuard extends AuthGuard('local') {}
```

Esse guardião vai estender a classe `AuthGuard` que contém as funcionalidades da biblioteca `passport`, permitindo que seja feito o uso do mecanismo JWT. Ao estender a classe é preciso informar qual estratégia será utilizada pelo guardião para verificação. No contexto de criação do JWT, essa estratégia é a `local`.



### 2. Implementar o método para validação de usuário

Para dar seguimento ao processo de autenticação, é preciso antes validar a identidade do usuário, ou seja verificar se o e-mail fornecido corresponde a senha informada. Para tanto, vamos criar o método `validateUser(...)` no `AuthService`.

Esse método será responsável por receber o e-mail e senha do usuário e verificar se encontra um registro correspondente na base:
1. Busca-se um usuário na base de dados que corresponda ao e-mail informado
2. Uma vez encontrado o usuário, verifica-se com a função `compareSync(...)` da bilbioteca *bcrypt* se a senha informada corresponde a senha do registro cadastrado no banco
3. Senha sendo compatível, retorna-se os dados do usuário removendo-se a senha do objeto
4. Caso haja falha em quaisquer verificação, retorna-se `null`

```
async validateUser(email: string, pass: string): Promise<User> {
  const user = await this.userRepository
    .createQueryBuilder('user')
    .addSelect('user.password')
    .where('user.email = :email', { email })
    .getOne();

  if (user) {
    const isPasswordValid = await compareSync(pass, user.password);
    if (isPasswordValid) {
      const { password, ...result } = user;
      return result as User;
    }
  }

  return null;
}
```

*Observação:* o método de busca utilizado aqui segue a recomendação da [documentação oficial](https://typeorm.io/select-query-builder#hidden-columns).


### 3.  Implementar a estratégia local

A estratégia local é responsável por criar o token JWT que será utilizado no processo de autenticação pelo usuário. Esse token é criado com base nas informações do próprio usuário, uma vez confirmada sua identidade.









