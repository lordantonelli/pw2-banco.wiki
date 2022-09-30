Os relacionamentos sãs baseadas em campos comuns de cada tabela, geralmente envolvendo chaves primárias e estrangeiras. O mapeamentos destes relacionamentos com o uso da biblioteca TypeORM pode ser feito de três formas:

* `Um-para-um` - Cada linha na tabela primária tem uma e apenas uma linha associada na tabela estrangeira. Para utilizar esse mapeamento, deve-se incluir a anotação `@OneToOne()` junto ao campo de associação para definir esse tipo de relação.
* `Um-para-muitos/muitos-para-um` - Cada linha na tabela primária tem uma ou mais linhas relacionadas na tabela estrangeira. Para utilizar esse mapeamento, deve-se incluir as anotações `@OneToMany()` na entidade que contém os registros que estão relacionados e `@ManyToOne()` na entidade relacionada que terá "id de relação" (chave estrangeira).
* `Muitos-para-muitos` - Cada linha na tabela primária tem muitas linhas relacionadas na tabela estrangeira e cada registro na tabela estrangeira tem muitas linhas relacionadas na tabela primária. Para utilizar esse mapeamento, deve-se incluir a anotação `@ManyToMany()` junto ao campo de associação para definir esse tipo de relação.

# Funcionalidades de Estado

### 1. Criar a estrutura de arquivos para gerência (CRUD) de estados

Vamos gerar um módulo para gerência dos estados brasileiros:

```
$ nest g resource states --no-spec
   ? What transport layer do you use? REST API
   ? Would you like to generate CRUD entry points? Yes
```

### 2. Entidade do banco de dados

Aqui serão incluídas todas as propriedades para caracterizar o estado:
* Nome
* Sigla

```
import { BaseEntity } from '@shared/entities';
import { Column, Entity } from 'typeorm';

@Entity()
export class State extends BaseEntity {
  @Column()
  name: string;

  @Column({ unique: true, length: 2 })
  acronym: string;
}
```

### 3. Incluir o uso do repositório no service

Para manipulação das operações de CRUD, será utilizado o padrão _Repository_. Para tanto, deve-se injetar o uso dessa dependência no construtor da classe de _service_. A injeção de dependência será feita por meio da anotação @InjectRepository() que recebe como parâmetro a entidade a ser manipulada.

```
constructor(@InjectRepository(State) private repository: Repository<State>) {}
```


### 4. Implementar as regras de validação do DTO do método de criação de registros

Na criação de novos registros de usuários serão solicitados os dados de "Nome" e "sigla" do estado.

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

Na edição de registros, não precisa ser alterado nada sobre o arquivo padrão criado.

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



