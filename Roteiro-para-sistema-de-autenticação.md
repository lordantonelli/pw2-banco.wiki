# Configurações gerais
### 1. Instalar as dependências de produção

* `passport` -> biblioteca que implementa um _middleware_ de autenticação
* `passport-jwt` -> estratégia de autenticação [JWT](https://jwt.io/)
* `passport-local` -> estratégia de autenticação Local
* `@nestjs/passport` -> biblioteca de arquivos auxiliares do NestJS para uso da biblioteca passport
* `@nestjs/jwt` -> biblioteca de arquivos auxiliares do NestJS para uso do JWT
* `bcrypt` -> biblioteca de criptografia de senhas
* `@nestjs/config` -> biblioteca para configurar o uso de variáveis de ambiente


Comando para instalar tudo ao mesmo tempo:
```
npm i @nestjs/passport @nestjs/jwt bcrypt passport passport-jwt passport-local @nestjs/config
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

Além disso, vamos configurar a aplicação para suportar o uso de variáveis de ambiente (`.env`). Para tanto, é preciso importar o módulo `ConfigModule` no módulo principal da aplicação (`AppModule`).

```
import { Module } from '@nestjs/common';
import { ConfigModule } from '@nestjs/config';

@Module({
  imports: [ConfigModule.forRoot({ isGlobal: true })],
})
export class AppModule {}
```

Por fim, criar o arquivo `.env` no diretório raiz do projeto, com o seguinte conteúdo:

```
JWT_SECRET="uma texto secreto para usar na autenticação"
```

O texto ser qualquer string, a partir da qual será feito o hashing da assinatura do token JWT. Quanto mais complexo for o texto, mais seguro será o token JWT.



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
import { BaseEntity } from '@shared/entities';
import { hashSync } from 'bcrypt';
import { BeforeInsert, Column, Entity } from 'typeorm';

@Entity()
export class User extends BaseEntity {
  @Column()
  name: string;

  @Column({ unique: true })
  email: string;

  @Column({ select: false })
  password?: string;

  @BeforeInsert()
  hashPassword() {
    this.password = hashSync(this.password, 10);
  }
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
    const user = this.repository.create(createUserDto);
    const { password, ...result } = await this.repository.save(user);
    return result as User;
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

  async findByEmail(email: string, includePassowrd: boolean = false): Promise<User> {
    const user = await this.repository
      .createQueryBuilder('user')
      .addSelect('user.password')
      .where('user.email = :email', { email })
      .getOne();

    if (includePassowrd) {
      return user;
    } else {
      const { password, ...result } = user;
      return result as User;
    }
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

**Observação:** o método `findByEmail` utilizado aqui segue a recomendação da [documentação oficial](https://typeorm.io/select-query-builder#hidden-columns). Esse é o método que será utilizado para localizar o usuário no processo de autenticação (login).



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


**Observação:** este guardião será utilizado apenas no contexto de login.


### 2. Implementar o método para validação de usuário

Para dar seguimento ao processo de autenticação, é preciso antes validar a identidade do usuário, ou seja verificar se o e-mail fornecido corresponde a senha informada. Para tanto, vamos criar o método `validateUser(...)` no `AuthService`.

Esse método será responsável por receber o e-mail e senha do usuário e verificar se encontra um registro correspondente na base:
1. Busca-se um usuário na base de dados que corresponda ao e-mail informado
2. Uma vez encontrado o usuário, verifica-se com a função `compareSync(...)` da bilbioteca *bcrypt* se a senha informada corresponde a senha do registro cadastrado no banco
3. Senha sendo compatível, retorna-se os dados do usuário removendo-se a senha do objeto
4. Caso haja falha em quaisquer verificação, retorna-se `null`

```
async validateUser(email: string, pass: string): Promise<User> {
  const user = await this.usersService.findByEmail(email, true);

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


### 3.  Implementar a estratégia local

A estratégia local é responsável por criar o token JWT que será utilizado no processo de autenticação pelo usuário. Esse token é criado com base nas informações do próprio usuário, uma vez confirmada sua identidade.

```
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { Strategy } from 'passport-local';

import { AuthService } from '../auth.service';
import { User } from '../users/entities/user.entity';

@Injectable()
export class LocalStrategy extends PassportStrategy(Strategy) {
  constructor(private authService: AuthService) {
    super({ usernameField: 'email' });
  }

  async validate(email: string, password: string): Promise<User> {
    const user = await this.authService.validateUser(email, password);
    if (!user) {
      throw new UnauthorizedException('Email address or password provided is incorrect.');
    }
    return user;
  }
}
```

Essa estratégia vai estender `PassportStrategy` que contém as funcionalidades da biblioteca `passport`, permitindo que seja feito a criação do token JWT. Ao estender a classe é preciso informar qual estratégia será utilizada pela estratégia. No contexto de criação do JWT, essa estratégia é a `Strategy` (estratégia local). Além disso, o padrão de campo para utilizado pra autenticação esperado pela estratégia Local do *passport* é o `username`. Portanto, como estamos utilizando o "e-mail", devemos informar à estratégia qual o nome do campo que iremos utilizar por meio do `usernameField`. Por fim, ao estender `PassportStrategy`, deve-se implementar o método `validate(...)` que recebe um _username_ e senha, o qual deverá retornar o usuário a partir dessas informações.

Como as estratégias são _providers_, elas devem ser declaradas obrigatoriamente no módulo para que estejam disponíveis para uso. 

```
@Module({
  imports: [UsersModule],
  controllers: [AuthController],
  providers: [AuthService, LocalStrategy]
})
export class AuthModule {}
```

### 4. Criar uma anotação customizada para recuperar usuário

Uma vez que a autenticação do usuário ocorreu com sucesso, o guardião se encarregará de colocar os dados do usuário no objeto da requisição com a propriedade `user`. De modo a facilitar a recuperação dessa informação nos métodos dos _controllers_, vamos criar uma anotação customizada que trata o objeto da requisição e retorna apenas o dado necessário. Neste caso, as informações do usuário.

```
import { createParamDecorator, ExecutionContext } from '@nestjs/common';
import { User } from 'src/auth/users/entities/user.entity';

export const CurrentUser = createParamDecorator((data: never, ctx: ExecutionContext): User => {
  const request = ctx.switchToHttp().getRequest();
  return request.user;
});
```

Maiores informações sobre a criação de anotações customizadas podem sem consultadas na [documentação oficial](https://docs.nestjs.com/custom-decorators).


### 5. Implementar rota para gerar o token JWT

O guardião e a estratégia acima serão responsáveis por validar as informações fornecidas pelo usuário e confirmar sua identidade na rota de login. Portanto, o método de login no `AuthController` deve recuperar a informação do usuário já validado e criar o token JWT que será utilizado para autenticação nas demais rotas seguras:

```
@Post('login')
@HttpCode(HttpStatus.OK)
@UseGuards(LocalAuthGuard)
login(@CurrentUser() user: User) {
  return this.authService.login(user);
}
```

No `AuthService`, o método de login deverá criar um objeto `payload` para compor as informações do token JWT. Esse objeto deverá conter as informações que deseja-se enviar juntamente ao token e não devem conter informações sensíveis. Por fim, basta chamar o _service_ que faz a criação do token e retornar um objeto com essas informações:

```
constructor(private readonly jwtService: JwtService) {}

async login(user: User): Promise<UserToken> {
  const payload: UserPayload = {
    sub: user.id,
    email: user.email,
    name: user.name,
  };

  return {
    access_token: this.jwtService.sign(payload),
  };
}
```

No método acima, estamos empregando duas tipagens customizadas. A primeira (`UserPayload`) é responsável por definir um tipo para o objeto `payload`, a qual será utilizada posteriormente não recuperação dessa informação quando o token for utilizado para autenticação em outras rotas. Além das informações extras que forem definidas para compor o payload, deve-se incluir uma propriedade `sub` que é responsável por conter a informação de identificação do usuário (por exemplo, o ID do banco de dado) que será incluída manualmente, além de prever as propriedades `iat` (timestamp de quando o token foi criado) e `exp` (timestamp de quando o token irá expirar) que serão inseridas automaticamente quando o token for gerado.

```
export interface UserPayload {
  sub: number;
  email: string;
  name: string;
  iat?: number;
  exp?: number;
}
```

A segunda tipagem é o retorno do método (`UserToken`), que deve conter duas propriedades: 
* `access_token` - o token JWT que foi gerado
* `token_type` - o tipo de token a ser utilizado no processo de autenticação

```
export interface UserToken {
  access_token: string;
  token_type: string;
}
```

Por fim, deve-se importar o módulo `JwtModule` para disponibilizar as funcionalidade de geração de token. Este módulo precisa ser configurado minimamente com um código secreto (que só aplicação back-end tenha acesso) e a data de expiração que o token terá:

```
import { Module } from '@nestjs/common';
import { ConfigService } from '@nestjs/config';
import { JwtModule } from '@nestjs/jwt';

import { AuthController } from './auth.controller';
import { AuthService } from './auth.service';
import { LocalStrategy } from './strategies/local.strategy';
import { UsersModule } from './users/users.module';

@Module({
  imports: [
    UsersModule,
    JwtModule.registerAsync({
      useFactory: (configService: ConfigService) => {
        return {
          secret: configService.get<string>('JWT_SECRET'),
          signOptions: { expiresIn: '1h' },
        };
      },
      inject: [ConfigService],
    }),
  ],
  controllers: [AuthController],
  providers: [AuthService, LocalStrategy],
})
export class AuthModule {}

```














### 6. Criar uma anotação customizada para identificar rotas públicas

Em vez de se incluir o guardião de rota em cada um dos _controllers_ e métodos que devem ser acessados apenas por usuários autenticados, faremos isso de forma global, tornando todas as rotas restritas de acesso público. Isso garante que não esqueceremos acidentalmente de proteger uma rota que deveria ser restrita. 

Nesse caso, caso se queria que uma rota tenha acesso público, vamos criar uma anotação para ser incluída junto ao método que será acessado publicamente pela rota:

```
import { SetMetadata } from '@nestjs/common';

export const IS_PUBLIC_KEY = 'isPublic';
export const IsPublic = () => SetMetadata(IS_PUBLIC_KEY, true);
```

Maiores informações sobre a criação deste tipo de anotações customizadas podem sem consultadas na [documentação oficial](https://docs.nestjs.com/guards).


### 7. Implementar o guardião JWT

O guardião JWT será responsável por verificar o token JWT fornecido juntamente com a requisição é válido. Para tanto, vamos criar o arquivo `src/auth/guards/jwt-auth.guard.ts` com o seguinte código:

```
import { ExecutionContext, Injectable } from '@nestjs/common';
import { Reflector } from '@nestjs/core';
import { AuthGuard } from '@nestjs/passport';
import { IS_PUBLIC_KEY } from '@shared/decorators/is-public.decorator';
import { Observable } from 'rxjs';

@Injectable()
export class JwtAuthGuard extends AuthGuard('jwt') {
  constructor(private reflector: Reflector) {
    super();
  }

  canActivate(context: ExecutionContext): boolean | Promise<boolean> | Observable<boolean> {
    const isPublic = this.reflector.getAllAndOverride<boolean>(IS_PUBLIC_KEY, [
      context.getHandler(),
      context.getClass(),
    ]);

    if (isPublic) {
      return true;
    }

    return super.canActivate(context);
  }
}
```

Esse guardião vai estender a classe `AuthGuard` que contém as funcionalidades da biblioteca `passport`, permitindo que seja feito o uso do mecanismo JWT. Ao estender a classe é preciso informar qual estratégia será utilizada pelo guardião para verificação. No contexto de verificação do JWT, essa estratégia é a `jwt`.

Como este guardião será utilizado de forma global (aplicado em todas as rotas), deve-se verificar no método `canActivate` se a rota possui a anotação `@IsPublic()`, de forma a evitar que o processo de validação do token seja empregado.

Por fim, para empregar este guardião de forma global, deve-se inseri-lo nos `providers` do módulo principal:

```
import { Module } from '@nestjs/common';
import { APP_GUARD } from '@nestjs/core';

import { JwtAuthGuard } from './auth/guards/jwt-auth.guard';

@Module({
  imports: [],
  controllers: [],
  providers: [{ provide: APP_GUARD, useClass: JwtAuthGuard }],
})
export class AppModule {}
```


### 8.  Implementar a estratégia JWT

A estratégia JWT é responsável por verificar a integridade e validade do token JWT fornecido na requisição pelo usuário.

```
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { PassportStrategy } from '@nestjs/passport';
import { ExtractJwt, Strategy } from 'passport-jwt';

import { UserPayload } from '../models/user-payload.model';
import { UsersService } from '../users/users.service';

@Injectable()
export class JwtStrategy extends PassportStrategy(Strategy) {
  constructor(private readonly usersService: UsersService) {
    super({
      jwtFromRequest: ExtractJwt.fromAuthHeaderAsBearerToken(),
      ignoreExpiration: false,
      secretOrKey: `${process.env.JWT_SECRET}`,
    });
  }

  async validate(payload: UserPayload): Promise<any> {
    try {
      return await this.usersService.findOne(payload.sub);
    } catch (e) {
      throw new UnauthorizedException('User not found');
    }
  }
}
```

Essa estratégia vai estender `PassportStrategy` que contém as funcionalidades da biblioteca `passport`, permitindo que seja feito a verificação do token JWT. Ao estender a classe é preciso informar qual estratégia será utilizada pela estratégia. No contexto de criação do JWT, essa estratégia é a `Strategy` (estratégia jwt). No construtor, é necessário informar como o token está sendo enviado na requisição, se deve-se ou não ignorar a validade do token e qual a chave secreta utilizada para gerar o token originalmente. Por fim, ao estender `PassportStrategy`, deve-se implementar o método `validate(...)` que recebe o payload utilizado para criar o token, o qual deverá retornar o usuário a partir dessas informações.

Como as estratégias são _providers_, elas devem ser declaradas obrigatoriamente no módulo para que estejam disponíveis para uso. 

```
@Module({
  ...
  providers: [AuthService, LocalStrategy, JwtStrategy],
})
export class AuthModule {}
```

### 9. Liberar a rota de login para acesso público

Como a rota de login é utilizada para criar o token JWT a partir das credenciais do usuário, esta rota não deve ser restrita. Portanto, deve-se adicionar a anotação `@IsPublic()`nela.

```
@IsPublic()
@Post('login')
@HttpCode(HttpStatus.OK)
@UseGuards(LocalAuthGuard)
login(@CurrentUser() user: User) {
  return this.authService.login(user);
}
```


