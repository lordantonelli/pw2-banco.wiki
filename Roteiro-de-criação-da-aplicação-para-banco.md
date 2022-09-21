# Configurações gerais

### 1. Instalar as dependências de validação

```
npm i --save class-validator class-transformer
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








# Funcionalidade de Agências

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

### 3. Implementar as regras de validação do DTO do método de criação de registros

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

### 3. Implementar o método para criação de registros

Neste método, cria-se um novo objeto do tipo `BankBranch` para incluir os dados enviados pela requisição do usuário. Além das informações do DTO, será necessário informar também que a agência em criação está ativa. Por fim, basta invocar o método `.save()` para persistir a instância do objeto na base de dados.

```
create(createBankBranchDto: CreateBankBranchDto): Promise<BankBranch> {
  const bankBranch: BankBranch = new BankBranch();
  bankBranch.name = createBankBranchDto.name;
  bankBranch.code = createBankBranchDto.code;
  bankBranch.isActive = true;

  return bankBranch.save();
}
```
