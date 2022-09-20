Os _controllers_ são responsáveis ​​por lidar com requisições recebidas e retornar respostas ao cliente. Para tanto, as requisições recebidas passam por um mecanismo de roteamento, o qual é responsável por identificar qual _controller_ deve ser invocado para responder a solicitação. Em geral, _controllers_ tem ao menos uma rota associada.

## Estrutura base

Em NestJS, os _controllers_ são classes que possuem a [anotação (ou _decorator_)](https://www.typescriptlang.org/pt/docs/handbook/Decorators.html) `@Controller()`. São essas anotações associam as classes aos metadados necessários, permitindo que o NestJS crie um mapa de roteamento para responder as solicitações dos usuários.

Para criar um controlador usando a CLI, basta executar o comando:
```
$ nest g controller cats
```

Este comando irá gerar o arquivo `cats.controller.ts`:

```
import { Controller } from '@nestjs/common';

@Controller('cats')
export class CatsController {}
```

Além disso, ele incluir o registro do _controller_ criado ao módulo que este está associado. Essa inclusão é obrigatória para que o NestJS tome conhecimento da existência do _controller_ e possa disponibilizar o acesso a ele por meio das rotas. O arquivo do AppModule ficará assim:

```
import { Module } from '@nestjs/common';
import { AppController } from './app.controller';
import { AppService } from './app.service';
import { CatsController } from './cats/cats.controller';

@Module({
  imports: [],
  controllers: [AppController, CatsController],
  providers: [AppService],
})
export class AppModule {}
```

Como toda classe, os _controllers_ devem disponibilizar métodos para acesso às suas funcionalidades, sendo estes invocados quando o cliente faz alguma requisição ao servidor. Portanto, todo método que responda às requisições devem possuir uma anotação pertinente ao tipo de requisição HTTP realizada. As mais comuns são:
* `@Get()` - Método HTTP utilizado para retornar dados ao cliente. Ex.: listagens ou registros específicos;
* `@Post()` - Método HTTP utilizado para receber dados e armazenar no servidor. Ex.: novos cadastros;
* `@Put()` - Método HTTP utilizado para receber dados e atualizar os registros a partir das informações recebidas. Ex.: Edição de registros;
* `@Delete()` - Método HTTP utilizado para remoção de informações do servidor. Ex.: deletar registros.

Lembrando que as anotações devem preceder a assinatura do método correspondente:

```
import { Controller, Get, Post } from '@nestjs/common';

@Controller()
export class CatsController {
  @Post()
  create(): string {
    return 'This action adds a new cat';
  }

  @Get()
  findAll(): string {
    return 'This action returns all cats';
  }
}
```

Ao retorna uma resposta para a solicitação do cliente, o servidor envia junto um status. A configuração padrão no NestJS é retornar o código de status de resposta 200 para toda requisição em caso de sucesso, exceto para solicitações do tipo POST, as quais retornam o código 201. Esse comportamento padrão pode ser facilmente alterado ao adicionar a anotação `@HttpCode(...)` juntamente ao método que processará a requisição. Exemplo:

```
@Post()
@HttpCode(204)
create() {
  return 'This action adds a new cat';
}
```

Para saber mais sobre métodos HTTP e códigos de status, consulte: [https://developer.mozilla.org/pt-BR/docs/Web/HTTP](https://developer.mozilla.org/pt-BR/docs/Web/HTTP)

O retorno da resposta ao cliente, em geral, é o que o método retorna de informação. Quando o método retorna um tipo primitivo JavaScript (por exemplo, `string`, `number`, `boolean`), o NestJS enviará o valor diretamente, sem qualquer tratamento. Entretanto, quando o método retorna um objeto ou array, este será serializado automaticamente para JSON.



## Rotas

Como mencionado anteriormente, o acesso ao _controller_ e suas funcionalidades são feitas por meio do sistema de roteamento (uso de rotas). Para nomear uma rota que dê acesso ao _controller_, basta incluir um prefixo (nome do caminho) como parâmetro da anotação. Exemplo:

```
@Controller('cats')
export class CatsController { ... }
```
