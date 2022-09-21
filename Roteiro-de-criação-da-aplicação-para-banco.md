# Configurações gerais

### 1. Instalar as dependências de validação

```
npm i --save class-validator class-transformer
```

### 2. Instalar dependência para realizar paginação de registros

```
npm i nestjs-typeorm-paginate
```

### 3. Criar exceção para registros não encontrados

Primeiramente, é preciso configurar o arquivo `tsconfig.json` para mapear a importação das classes de exceção. Para tanto, deve incluir as seguintes configurações:

```
{
  "compilerOptions": {
    ...
    "paths": {
      "@exceptions": ["src/exceptions"],
      "@exceptions/*": ["src/exceptions/*"]
    }
  }
}
```

Em seguida, cria-se a pasta `exceptions` dentro do diretório `src/` para armazenar todas as exceções customizadas da aplicação. Por fim, cria-se a exceção para registros não encontrados na base de dados:

```
import { HttpException, HttpStatus } from '@nestjs/common';

export class RecordNotFoundException extends HttpException {
  constructor() {
    super('Record not found', HttpStatus.NOT_FOUND);
  }
}

```

Para facilitar a importação futura das exceções, recomenda-se a criação de um arquivo `index.ts` dentro do diretório `exceptions/` para exportar todas as exceções que existem na pasta. Exempo:

```
export * from './record-not-found.exception';
```


# Configurar o banco de dados

### 1. Instalar as dependências necessárias

Para este projetos, será utilizado a biblioteca [TypeORM](https://typeorm.io/) e banco de dados relacional [SQLite](https://www.sqlite.org/index.html).

```
npm install --save @nestjs/typeorm typeorm sqlite3
```

### 2. Adicionar as configurações com o banco de dados no módulo principal

Nas configurações, será especificado um caminho geral, o qual será responsável por identificar e mapear todas as entidades dentro da aplicação.

```
...
import { TypeOrmModule } from '@nestjs/typeorm';

@Module({
  imports: [
    TypeOrmModule.forRoot({
      type: 'sqlite',
      database: 'database/banco',
      entities: [__dirname + '/**/*.entity.{.ts,.js}'],
      synchronize: true,
    }),
  ],
  ...
})
export class AppModule {}
```








# Funcionalidade de Agências Bancárias

### 1. Criar a estrutura de arquivos para gerência (CRUD) de agências

Vamos utilizar o gerador de recursos para criar essa estrutura.

```
$ nest g resource bank-branchs --no-spec
   ? What transport layer do you use? REST API
   ? Would you like to generate CRUD entry points? Yes
```

### 2. Especificar as propriedades da agência no arquivo `bank-branch.entity.ts`

Aqui serão incluídas todas as propriedades para caracterizar uma agência bancária:

* Identificador (ID)
* Nome
* Código
* Flag para verificar a disponibilidade da agência (ativo/inativo)
* Data de criação do registro
* Data de última atualização do registro

```
import { BaseEntity, Column, CreateDateColumn, PrimaryGeneratedColumn, UpdateDateColumn } from 'typeorm';

@Entity()
export class BankBranch extends BaseEntity {
  @PrimaryGeneratedColumn()
  id: number;

  @Column({ length: 255 })
  name: string;

  @Column('int')
  code: number;

  @Column()
  isActive: boolean;

  @CreateDateColumn()
  dateCreated: Date

  @UpdateDateColumn()
  lastUpdated: Date
}
```

### 3. Incluir o uso do repositório no _service_

Para manipulação das operações de CRUD, será utilizado o padrão Repository. Para tanto, deve-se injetar o uso dessa dependência no construtor da classe de _service_. A injeção de dependência será feita por meio da anotação `@InjectRepository()` que recebe como parâmetro a entidade a ser manipulada.

```
constructor(@InjectRepository(BankBranch) private repository: Repository<BankBranch>) {}
```



### 4. Implementar as regras de validação do DTO do método de criação de registros

Na criação de novos registros serão solicitados apenas os dados de "Nome" e "Código" da agência bancária.

```
import { IsInt, IsPositive, IsString, Min, MinLength } from 'class-validator';

export class CreateBankBranchDto {
  @IsString()
  @MinLength(3)
  name: string;

  @IsInt()
  @IsPositive()
  @Min(1)
  code: number;
}
```

### 5. Implementar o método para criação de registros

Neste método, cria-se um novo objeto do tipo `BankBranch` para incluir os dados enviados pela requisição do usuário. Além das informações do DTO, será necessário informar também que a agência em criação está ativa. Por fim, basta invocar o método `.save()` do repositório, passando como parâmetro a instância do objeto para persistida na base de dados.

```
create(createBankBranchDto: CreateBankBranchDto): Promise<BankBranch> {
  const bankBranch: BankBranch = new BankBranch();
  bankBranch.name = createBankBranchDto.name;
  bankBranch.code = createBankBranchDto.code;
  bankBranch.isActive = true;

  return this.repository.save(bankBranch);
}
```

### 6. Implementar o método para recuperar as informações de um registro específico

Este método recebe um identificador (ID) como parâmetro, o qual deve ser utilizado para localizar o registro na base de dados. Para localizar o registro, utiliza-se o método `.findOndeBy()` do repositório. Como as funções de acesso ao banco de dados são assíncronas, precisamos esperar a localização do registro utilizando a instrução `await`. Após a execução da consulta, se nada for localizado, o valor `null` será retornado, o qual precisa ser tratado para gerar uma exceção de registro não localizado. Caso contrário, o objeto encontrado é retornado pelo método de busca do _service_.

```
async findOne(id: number): Promise<BankBranch> {
  const bankBranch = await this.repository.findOneBy({ id });

  if (!bankBranch) {
    throw new RecordNotFoundException();
  }

  return bankBranch;
}
```

Antes de finalizar, precisa-se alterar o método de busca no _controller_ para incluir a validação do parâmetro:

```
@Get(':id')
findOne(@Param('id', ParseIntPipe) id: number) {
  return this.bankBranchsService.findOne(id);
}
```


### 7. Implementar o método para remover um registro específico

Este método recebe um identificador (ID) como parâmetro, o qual deve ser utilizado para remover o registro na base de dados. Para executar a operação de remoção do registro, utiliza-se o método `.delete()` do repositório. Como as funções de acesso ao banco de dados são assíncronas, precisamos esperar a localização do registro utilizando a instrução `await`. Após a execução da consulta, será retornado um objeto que contém a propriedade `affected`, a qual traz a informação da quantidade de registros afetados na operação. Se nada for localizado, tal propriedade trará o valor 0, o qual precisa ser tratado para gerar uma exceção de registro não localizado. Caso contrário, o objeto foi removido da base de dados e um valor booleano `true` é retornado.

```
async remove(id: number): Promise<boolean> {
  const bankBranch = await this.repository.delete(id);

  if (!bankBranch?.affected) {
    throw new RecordNotFoundException();
  }

  return true;
}
```

Antes de finalizar, precisa-se alterar o método de remoção no _controller_ para incluir a validação do parâmetro:

```
@Delete(':id')
remove(@Param('id', ParseIntPipe) id: number) {
  return this.bankBranchsService.remove(id);
}
```


### 8. Implementar as regras de validação do DTO do método de edição de registros

Na edição de registros, além das informações solicitadas para criação, será permitido informar se a agência bancária está ativa ou inativa.

```
import { PartialType } from '@nestjs/mapped-types';
import { IsBoolean, IsOptional } from 'class-validator';

import { CreateBankBranchDto } from './create-bank-branch.dto';

export class UpdateBankBranchDto extends PartialType(CreateBankBranchDto) {
  @IsBoolean()
  @IsOptional()
  isActive?: boolean;
}
```


### 9. Implementar o método para edição de um registro específico

Este método recebe um identificador (ID) como parâmetro, o qual deve ser utilizado para encontrar o registro na base de dados a ser editado. Para executar a operação de edição do registro, utiliza-se o método `.update()` do repositório, o qual recebe como parâmetro: o ID a ser editado e um objeto com as propriedades que serão alteradas.

Como as funções de acesso ao banco de dados são assíncronas, precisamos esperar a conclusão da operação por meio da instrução `await`. Após a alteração do registro, busca-se o dado na base, de modo a retornar o registro com as informações atualizadas para o usuário. Se nada for localizado, o valor `null` será retornado, o qual precisa ser tratado para gerar uma exceção de registro não localizado. Caso contrário, o objeto encontrado é retornado pelo método de busca do _service_.

```
async update(id: number, updateBankBranchDto: UpdateBankBranchDto): Promise<BankBranch> {
  await this.repository.update(id, updateBankBranchDto);
  const bankBranch = await this.repository.findOneBy({ id });
  if (!bankBranch) {
    throw new RecordNotFoundException();
  }

  return bankBranch;
}
```

Antes de finalizar, precisa-se alterar o método de edição no _controller_ para incluir a validação do parâmetro:

```
@Patch(':id')
update(@Param('id', ParseIntPipe) id: number, @Body() updateBankBranchDto: UpdateBankBranchDto) {
  return this.bankBranchsService.update(id, updateBankBranchDto);
}
```



### 10. Implementar o método para listar os registros

Para implementar esse método, deve-se alterar a passagem de parâmetros, de modo a receber as informações para filtragem e paginação dos dados. Assim, deve-se incluir os seguintes parâmentro:
* `options: IPaginationOptions` - parâmetro obrigatório que contém as informações para paginação da listagem;
* `search?: string` - parâmetro opcional que contém a _string_ de busca para filtrar os dados a serem retornados.

No caso deste método, o repositório será utilizado apenas como parâmetro da função `paginate()`, a qual recebe também as informações de paginação e o filtro dos dados.

```
findAll(options: IPaginationOptions, search?: string): Promise<Pagination<BankBranch>> {
  const where: FindOptionsWhere<BankBranch> = {};
  if (search) {
    where.name = ILike(`%${search}%`);
  }

  return paginate<BankBranch>(this.repository, options, { where });
}
```

Antes de finalizar, precisa-se alterar o método de listagem no _controller_ para recuperar as informações de filtragem e paginação das informações:

```
@Get()
findAll(
  @Query('page', new DefaultValuePipe(1), ParseIntPipe) page: number = 1,
  @Query('limit', new DefaultValuePipe(10), ParseIntPipe) limit: number = 10,
  @Query('search') search: string,
) {
  return this.bankBranchsService.findAll({ page, limit }, search);
}
```


