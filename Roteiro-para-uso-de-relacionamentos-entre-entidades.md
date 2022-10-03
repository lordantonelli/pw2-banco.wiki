Os relacionamentos sãs baseadas em campos comuns de cada tabela, geralmente envolvendo chaves primárias e estrangeiras. O mapeamentos destes relacionamentos com o uso da biblioteca TypeORM pode ser feito de três formas:

* `Um-para-um` - Cada linha na tabela primária tem uma e apenas uma linha associada na tabela estrangeira. Para utilizar esse mapeamento, deve-se incluir a anotação `@OneToOne()` junto ao campo de associação para definir esse tipo de relação.
* `Um-para-muitos/muitos-para-um` - Cada linha na tabela primária tem uma ou mais linhas relacionadas na tabela estrangeira. Para utilizar esse mapeamento, deve-se incluir as anotações `@OneToMany()` na entidade que contém os registros que estão relacionados e `@ManyToOne()` na entidade relacionada que terá "id de relação" (chave estrangeira).
* `Muitos-para-muitos` - Cada linha na tabela primária tem muitas linhas relacionadas na tabela estrangeira e cada registro na tabela estrangeira tem muitas linhas relacionadas na tabela primária. Para utilizar esse mapeamento, deve-se incluir a anotação `@ManyToMany()` junto ao campo de associação para definir esse tipo de relação.

# Módulo para conter as funcionalidades centrais

Vamos criar um módulo "Core" para abrigar as funcionalidades que poderão ser acessadas por outros módulos do sistema.

```
nest g modulo core
```


# Funcionalidades de Estado

### 1. Criar a estrutura de arquivos para gerência (CRUD) de estados

Vamos gerar um módulo para gerência dos estados brasileiros:

```
$ nest g resource core/states --no-spec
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
import { IsString, IsUppercase, Length } from 'class-validator';

export class CreateStateDto {
  @IsString()
  name: string;

  @IsString()
  @Length(2, 2)
  @IsUppercase()
  acronym: string;
}
```

### 5. Implementar as regras de validação do DTO do método de edição de registros

Na edição de registros, não precisa ser alterado nada sobre o arquivo padrão criado.

```
import { PartialType } from '@nestjs/mapped-types';
import { CreateStateDto } from './create-state.dto';

export class UpdateStateDto extends PartialType(CreateStateDto) {}
```

### 6. Implementando as funcionalidades de CRUD

O processo de implementação a respeito das funcionalidades do CRUD para o _service_ e _controller_ que possibilita o gerenciamento dos usuários são feitas de acordo com a seguinte documentação: [criando funcionalidade de CRUD](https://github.com/lordantonelli/pw2-banco/wiki/Roteiro-de-cria%C3%A7%C3%A3o-da-aplica%C3%A7%C3%A3o-para-banco#funcionalidade-de-ag%C3%AAncias-banc%C3%A1rias)

#### _Service_

```
import { RecordNotFoundException } from '@exceptions';
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { IPaginationOptions, paginate, Pagination } from 'nestjs-typeorm-paginate';
import { FindManyOptions, ILike, Repository } from 'typeorm';

import { CreateStateDto } from './dto/create-state.dto';
import { UpdateStateDto } from './dto/update-state.dto';
import { State } from './entities/state.entity';

@Injectable()
export class StatesService {
  constructor(@InjectRepository(State) private repository: Repository<State>) {}

  async create(createStateDto: CreateStateDto): Promise<State> {
    const state = this.repository.create(createStateDto);
    return await this.repository.save(state);
  }

  findAll(options: IPaginationOptions, search?: string): Promise<Pagination<State>> {
    const where: FindManyOptions<State> = {};
    if (search) {
      where.where = [{ name: ILike(`%${search}%`) }, { acronym: ILike(`%${search}%`) }];
    }

    return paginate<State>(this.repository, options, where);
  }

  async findOne(id: number): Promise<State> {
    const state = await this.repository.findOneBy({ id });

    if (!state) {
      throw new RecordNotFoundException();
    }

    return state;
  }

  async update(id: number, updateStateDto: UpdateStateDto): Promise<State> {
    await this.repository.update(id, updateStateDto);
    return this.findOne(id);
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

import { CreateStateDto } from './dto/create-state.dto';
import { UpdateStateDto } from './dto/update-state.dto';
import { StatesService } from './states.service';

@Controller('states')
export class StatesController {
  constructor(private readonly statesService: StatesService) {}

  @Post()
  create(@Body() createStateDto: CreateStateDto) {
    return this.statesService.create(createStateDto);
  }

  @Get()
  findAll(
    @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number = 1,
    @Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number = 10,
    @Query('search') search: string,
  ) {
    return this.statesService.findAll({ page, limit }, search);
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.statesService.findOne(id);
  }

  @Patch(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() updateStateDto: UpdateStateDto) {
    return this.statesService.update(id, updateStateDto);
  }

  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.statesService.remove(id);
  }
}
```


# Funcionalidades de Cidades

### 1. Criar a estrutura de arquivos para gerência (CRUD) de cidades

Vamos gerar um módulo para gerência dos estados brasileiros:

```
$ nest g resource core/cities --no-spec
   ? What transport layer do you use? REST API
   ? Would you like to generate CRUD entry points? Yes
```

### 2. Entidade do banco de dados

Aqui serão incluídas todas as propriedades para caracterizar o estado:
* Nome
* Estado

```
import { BaseEntity } from '@shared/entities';
import { State } from 'src/core/states/entities/state.entity';
import { Column, Entity, ManyToOne, Unique } from 'typeorm';

@Entity()
@Unique(['name', 'state'])
export class City extends BaseEntity {
  @Column()
  name: string;

  @ManyToOne(() => State, { eager: true })
  state: State;
}
```

Como a propriedade "estado" deve ser um objeto do tipo `State`, devemos expressar o relacionamento entre as tabelas. Como para cada cidade terá apenas um estado, deve-se utilizar a anotação `@ManyToOne()` na propriedade que representa o relacionamento. Essa anotação deve estar presente obrigatoriamente na entidade que contém a chave estrangeira.

A anotação `@ManyToOne()` deve ter ao menos um parâmetro, o qual é deve conter uma função, cujo retorno deve ser o tipo do objeto mapeado: `() => State`. No caso acima, foi expresso ainda as configurações deste mapeamento, tal como o `eager`, cujo o valor `true` obriga o carregamento do objeto relacionado ao item principal ser carregado. Em outras palavras, o objeto cidade sempre será composto pelo objeto estado em todas as consultas.

O relacionamento inverso pode ser feito por meio da anotação `@OneToMany()`. Para maiores detalhes, consulte a [documentação oficial](https://typeorm.io/many-to-one-one-to-many-relations).


### 3. Incluir o uso do repositório no service

Para manipulação das operações de CRUD, será utilizado o padrão _Repository_. Para tanto, deve-se injetar o uso dessa dependência no construtor da classe de _service_. A injeção de dependência será feita por meio da anotação @InjectRepository() que recebe como parâmetro a entidade a ser manipulada.

```
constructor(@InjectRepository(City) private repository: Repository<City>) {}
```


### 4. Implementar as regras de validação do DTO do método de criação de registros

Na criação de novos registros de usuários serão solicitados os dados de "Nome" e "Estado" da cidade.

```
import { RelationEntityDto } from '@shared/dto';
import { Type } from 'class-transformer';
import { IsDefined, IsNotEmpty, IsNotEmptyObject, IsObject, IsString, MinLength, ValidateNested } from 'class-validator';
import { State } from 'src/core/states/entities/state.entity';

export class CreateCityDto {
  @IsString()
  @MinLength(3)
  @IsNotEmpty()
  name: string;

  @ValidateNested()
  @Type(() => RelationEntityDto)
  @IsObject()
  @IsDefined()
  @IsNotEmptyObject()
  state: State;
}
```

A anotação `@Type()` atua em conjunto com a `@ValidateNested()` para fazer a validação do conteúdo da propriedade `state`, uma vez que ela representará um objeto a ser armazenado. Para tanto, a anotação `@Type()` recebe uma função, cujo o retorno é o tipo de dado a ser validado.

No caso de relacionamentos, espera-se receber o identificador (ID) dos objetos que irão compor o objeto principal. Neste caso, tendo em vista que esse objeto será utilizado constantemente, criamos um DTO exclusivo em: `src/shared/dto/relation-entity.dto.ts`.

```
import { IsInt, IsPositive } from 'class-validator';

export class RelationEntityDto {
  @IsInt()
  @IsPositive()
  id: number;
}
```

### 5. Implementar as regras de validação do DTO do método de edição de registros

Na edição de registros, não precisa ser alterado nada sobre o arquivo padrão criado.

```
import { PartialType } from '@nestjs/mapped-types';
import { CreateCityDto } from './create-city.dto';

export class UpdateCityDto extends PartialType(CreateCityDto) {}
```

### 6. Implementando as funcionalidades de CRUD

O processo de implementação a respeito das funcionalidades do CRUD para o _service_ e _controller_ que possibilita o gerenciamento dos usuários são feitas de acordo com a seguinte documentação: [criando funcionalidade de CRUD](https://github.com/lordantonelli/pw2-banco/wiki/Roteiro-de-cria%C3%A7%C3%A3o-da-aplica%C3%A7%C3%A3o-para-banco#funcionalidade-de-ag%C3%AAncias-banc%C3%A1rias)

#### _Service_

```
import { RecordNotFoundException } from '@exceptions';
import { Injectable } from '@nestjs/common';
import { InjectRepository } from '@nestjs/typeorm';
import { IPaginationOptions, paginate, Pagination } from 'nestjs-typeorm-paginate';
import { FindManyOptions, ILike, Repository } from 'typeorm';

import { CreateCityDto } from './dto/create-city.dto';
import { UpdateCityDto } from './dto/update-city.dto';
import { City } from './entities/city.entity';

@Injectable()
export class CitiesService {
  constructor(@InjectRepository(City) private repository: Repository<City>) {}

  create(createCityDto: CreateCityDto): Promise<City> {
    const city = this.repository.create(createCityDto);
    return this.repository.save(city);
  }

  findAll(options: IPaginationOptions, search?: string): Promise<Pagination<City>> {
    const where: FindManyOptions<City> = {};
    if (search) {
      where.where = [{ name: ILike(`%${search}%`) }];
    }

    return paginate<City>(this.repository, options, where);
  }

  async findOne(id: number): Promise<City> {
    const city = await this.repository.findOneBy({ id });

    if (!city) {
      throw new RecordNotFoundException();
    }

    return city;
  }

  async update(id: number, updateCityDto: UpdateCityDto): Promise<City> {
    await this.repository.update(id, updateCityDto);
    return this.findOne(id);
  }

  async remove(id: number) {
    const city = await this.repository.delete(id);

    if (!city?.affected) {
      throw new RecordNotFoundException();
    }

    return true;
  }
}
```


#### _Controller_

```
import { Body, Controller, DefaultValuePipe, Delete, Get, Param, ParseIntPipe, Patch, Post, Query } from '@nestjs/common';

import { CitiesService } from './cities.service';
import { CreateCityDto } from './dto/create-city.dto';
import { UpdateCityDto } from './dto/update-city.dto';

@Controller('cities')
export class CitiesController {
  constructor(private readonly citiesService: CitiesService) {}

  @Post()
  create(@Body() createCityDto: CreateCityDto) {
    return this.citiesService.create(createCityDto);
  }

  @Get()
  findAll(
    @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number = 1,
    @Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number = 10,
    @Query('search') search: string,
  ) {
    return this.citiesService.findAll({ page, limit }, search);
  }

  @Get(':id')
  findOne(@Param('id', ParseIntPipe) id: number) {
    return this.citiesService.findOne(id);
  }

  @Patch(':id')
  update(@Param('id', ParseIntPipe) id: number, @Body() updateCityDto: UpdateCityDto) {
    return this.citiesService.update(id, updateCityDto);
  }

  @Delete(':id')
  remove(@Param('id', ParseIntPipe) id: number) {
    return this.citiesService.remove(id);
  }
}
```

**Observação:** Como o ID do estado foi informado na requisição de cadastro/edição, o próprio repositório se encarrega de fazer o vínculo ao registro adequado no banco.

# Funcionalidade de Endereços

Como a entidade de endereço poderá ser compartilhada por outras entidades, não vamos gerar uma funcionalidade de CRUD. Por outro lado, ainda teremos um módulo para abrigar as funcionalidades do endereço.

```
nest g module core/addresses
```

### 1. Entidade do banco de dados

Aqui serão incluídas todas as propriedades para caracterizar o endereço:
* Logradouro
* Número
* Complemento
* Bairro
* CEP
* Cidade
* Tipo

O tipo de endereço será mapeado como um ENUM. Para tanto, precisamos criar o tipo ENUM `AddressType` também. Além disso, será utilizado o relacionamento `um-para-muitos` para especificar a cidade.

```
import { BaseEntity } from '@shared/entities';
import { City } from 'src/core/cities/entities/city.entity';
import { Column, Entity, ManyToOne } from 'typeorm';

export enum AddressType {
  RESIDENTIAL = 'Residencial',
  BUSINESS = 'Comercial',
  FAMILY = 'Família',
  MAILING = 'Correspondência',
  OTHER = 'Outro',
}

@Entity()
export class Address extends BaseEntity {
  @Column()
  street: string;

  @Column({ nullable: true })
  number: number;

  @Column({ nullable: true })
  complement: string;

  @Column()
  district: string;

  @Column()
  zipcode: string;

  @ManyToOne(() => City, { eager: true })
  city: City;

  @Column({
    type: 'varchar',
    enum: AddressType,
    default: AddressType.RESIDENTIAL,
  })
  type: AddressType;
}
```

### 2. Implementar as regras de validação do DTO do método de criação de registros

Na criação de novos registros de usuários serão solicitados todos os dados que compõem o endereço.

```
import { RelationEntityDto } from '@shared/dto';
import { Type } from 'class-transformer';
import {
  IsDefined,
  IsEnum,
  IsInt,
  IsNotEmpty,
  IsNotEmptyObject,
  IsObject,
  IsOptional,
  IsString,
  MinLength,
  ValidateNested,
} from 'class-validator';

import { AddressType } from '../entities/address.entity';

export class CreateAddressDto {
  @IsString()
  @MinLength(3)
  @IsNotEmpty()
  street: string;

  @IsOptional()
  @IsInt()
  number?: number;

  @IsOptional()
  @IsString()
  complement?: string;

  @IsString()
  @MinLength(3)
  @IsNotEmpty()
  district: string;

  @IsString()
  @MinLength(3)
  @IsNotEmpty()
  zipcode: string;

  @IsEnum(AddressType)
  @IsNotEmpty()
  type: string;

  @ValidateNested()
  @Type(() => RelationEntityDto)
  @IsObject()
  @IsDefined()
  @IsNotEmptyObject()
  city: RelationEntityDto;
}
```

### 3. Implementar as regras de validação do DTO do método de edição de registros

Na edição de registros, não precisa ser alterado nada sobre o arquivo padrão criado.
```
import { PartialType } from '@nestjs/mapped-types';

import { CreateAddressDto } from './create-address.dto';

export class UpdateCityDto extends PartialType(CreateAddressDto) {}
```


# Complementar informações de agências bancárias

Vamos incluir as informações de endereço da agência bancária. Para tanto, vamos fazer algumas modificações no módulo `BankBranchs`.

### 1. Importar o módulo de Endereços

```
import { Module } from '@nestjs/common';
import { TypeOrmModule } from '@nestjs/typeorm';
import { AddressesModule } from 'src/core/addresses/addresses.module';

import { BankBranchsController } from './bank-branchs.controller';
import { BankBranchsService } from './bank-branchs.service';
import { BankBranch } from './entities/bank-branch.entity';

@Module({
  imports: [TypeOrmModule.forFeature([BankBranch]), AddressesModule],
  controllers: [BankBranchsController],
  providers: [BankBranchsService],
})
export class BankBranchsModule {}
```

### 2. Incluir a propriedade de endereços na entidade

```
@ManyToMany(() => Address, { cascade: true, eager: true, onDelete: 'CASCADE' })
@JoinTable({ name: 'bank_branch_addresses' })
addresses?: Address[];
```

Aqui estamos utilizando um relacionamento `@ManyToMany()`, responsável por permitir a criação de vários endereços, aproveitando a tabela de endereços já existente. Esse tipo de relacionamento irá criar uma tabela auxiliar para registrar o vínculo entre agências bancárias e endereços. Assim, deve-se incluir a anotação `@JoinTable()`. O nome da tabela pode ser customizado, informando-o no parâmetro da anotação por meio da propriedade `name`.

Para maiores informações sobre este relacionamento, consulte a [documentação oficial](https://typeorm.io/many-to-many-relations).

### 3. Complementar as regras de validação do DTO do método de criação de registros

```
@ValidateNested({ each: true })
@Type(() => CreateAddressDto)
@IsArray()
@IsOptional()
addresses?: Address[];
```

Como será recebido todos os dados do endereço para ser cadastrado, iremos validar esses dados por meio do DTO `CreateAddressDto`. Assim, objeto de cadastro de agências bancárias poderá também receber as informações de endereço para cadastro. A propriedade `addresses` receberá um _array_ contendo objetos do tipo `CreateAddressDto`.


### 4. Alterar o método de cadastro de registros

Como poderemos receber também os dados de endereço agora, temos que criar os objetos do tipo `Address` para compor os dados de endereço do objeto da agência bancária.

```
create(createBankBranchDto: CreateBankBranchDto): Promise<BankBranch> {
  const bankBranch = this.repository.create(createBankBranchDto);
  bankBranch.isActive = true;
  bankBranch.addresses = [];
  createBankBranchDto.addresses?.forEach((address) => {
    bankBranch.addresses.push(this.addressRepository.create(address));
  });

  return this.repository.save(bankBranch);
}
```
