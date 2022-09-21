# Módulos

Módulos são classes utilizadas para organizar a estrutura da aplicação.

## Estrutura base

A declaração dessas classes são acompanhadas da anotação `@Module()`, a qual conterá todos os metadados necessários para gerência do módulo em questão. 

Cada aplicação tem ao menos um módulo (módulo raiz), o qual é o ponto de partida que o NestJS utiliza para construir o grafo da aplicação. Em outras palavas, é a partir do módulo raiz que é disponibilizada a estrutura de dados interna que o NestJS usa para resolver os relacionamentos e dependências do módulo e _providers_.

A anotação `@Module()` recebe um único objeto cujas propriedades descrevem o módulo: 

* `providers` - os provedores de serviços que serão instanciados pelo injetor de dependências e que podem ser compartilhados pelo menos neste módulo;
* `controllers` - o conjunto de _controllers_ definidos neste módulo que devem ser instanciado;
* `imports` - a lista de módulos importados que exportam os provedores de serviços que são necessários neste módulo;
* `exports` - o subconjunto dos _providers_ que são fornecidos por este módulo e devem estar disponíveis em outros módulos que importam este módulo.


Para criar um módulo usando a CLI, basta executar o comando:
```
$ nest g module cats
```

Este comando irá gerar o arquivo `cats.module.ts`:

```
import { Module } from '@nestjs/common';

@Module({})
export class CatsModule {}
```
 A última coisa que precisa ser feita é importar este módulo para o módulo raiz (o `AppModule`, definido no arquivo `app.module.ts`).

## Observações

Para maiores informações, consulte a [documentação oficial](https://docs.nestjs.com/modules).


# _Controllers_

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
* `@Patch()` - Método HTTP utilizado para receber dados e atualizar os registros a partir das informações recebidas. Ex.: Edição de registros;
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

O mesmo também é aplicado ao mapeamento de rotas que dão acesso aos métodos do _controller_, ou seja, basta incluir um prefixo (nome do caminho) como parâmetro da anotação do tipo de requisição:

```
import { Controller, Get } from '@nestjs/common';

@Controller('cats')
export class CatsController {
  @Get('favorite')
  findAllFavorite(): string {
    return 'This action returns all favorite cats';
  }
}
```

A rota final (completa) é uma composição de todos os prefixos declarados até chegar ao método. Para o caso do exemplo acima, a rota completa seria uma requisição do tipo `GET` para `/cats/favorite`. Entretanto, essa composição completa pode incluir outros prefixos, tais como os declarados para os módulos ou até mesmo o prefixo global.

### Prefixo global

Há casos que podem ser necessário a definição de um prefixo de rota global, como por exemplo, definir mapeamento para diferentes versões da API REST. Nesses casos, deve-se alterar o arquivo `main.ts`, para incluir tal prefixo `app.setGlobalPrefix('v1')`:

```
import { NestFactory } from '@nestjs/core';
import { AppModule } from './app.module';

async function bootstrap() {
  const app = await NestFactory.create(AppModule);
  app.setGlobalPrefix('v1');
  await app.listen(3000);
}
bootstrap();

```

É importante destacar que quando esse prefixo é utilizado, todas as rotas da aplicação iniciam-se por ele. Exemplo: `/v1/cats/favorite`. Pode-se excluir rotas do prefixo global usando a seguinte instrução:

```
app.setGlobalPrefix('v1', {
  exclude: [{ path: 'health', method: RequestMethod.GET }],
});
```

Como alternativa, pode-se ainda especificar a rota como uma string (será aplicada a todos os métodos do _controller_):

```
app.setGlobalPrefix('v1', { exclude: ['cats'] });
```


### Uso de prefixo em módulos

Existem casos que pode ser necessário (e recomendável) definir um prefixo em um nível de módulo. Neste caso, todos os _controllers_ registrados dentro desse módulo passariam a ter este prefixo. Por exemplo, imagine uma aplicação REST que expõe várias rotas diferentes sendo usadas ​​por uma parte específica da aplicação, chamada "Dashboard". Nesse caso, em vez de repetir o prefixo dentro de cada controlador, pode-se utilizar um prefixo para o módulo `/dashboard` por meio do `RouterModule`:

```
@Module({
  imports: [
    DashboardModule,
    RouterModule.register([
      {
        path: 'dashboard',
        module: DashboardModule,
      },
    ]),
  ],
})
export class AppModule {}
```

Além disso, é possível definir estruturas hierárquicas. Isso significa que cada prefixo de módulo pode ter prefixos filhos para outros módulos. Neste caso, os filhos herdarão o prefixo de seus pais. No exemplo a seguir, o módulo `AdminModule` é registrado como um módulo pai de `DashboardModule`e `MetricsModule`.

```
RouterModule.register([
  {
    path: 'admin',
    module: AdminModule,
    children: [
      {
        path: 'dashboard',
        module: DashboardModule,
      },
      {
        path: 'metrics',
        module: MetricsModule,
      },
    ],
  },
]);
```

É importante ressaltar que para o caso de filhos, a rota completa é formada por toda a subárvore que dá acesso ao filho. Além disso, a instrução do `RouterModule` deve ser utilizada somente no módulo principal da aplicação (o que foi declarado no arquivo `main.ts`).




### Uso de prefixo como parâmetro de rota

Os prefixos de rotas podem ser utilizados para compor as informações da requisição do cliente. Por exemplo, em geral uma rota para visualizar um registro específico requer que seja informado algum identificador, por exemplo: `/cats/2`. Em termos de programação, fica inviável criar uma rota para cada identificador. Portanto, para esses casos, as rotas são compostas por parâmetros.

Os parâmetros de rotas são formados por prefixos (os quais seguem a nomenclatura de declaração de variável) precedidos por dois-pontos `:`. No caso do exemplo acima, a rota completa seria `/cats/:id`. Dessa forma, o cliente utiliza essa mesma rota, independentemente, de qual o registro ele quer solicitar, sendo o método responsável por recuperar a informação da rota e processar a requisição de acordo com o identificar passado.

Os prefixos de parâmetros podem ser utilizados para compor o prefixo de rota em qualquer nível da aplicação, incluindo o uso em conjunto com os prefixos clássicos. A seguir tem-se um exemplo completo de _controller_ com uso de prefixo de parâmetro.

```
import { Controller, Get } from '@nestjs/common';

@Controller('cats')
export class CatsController {
  @Get(':id')
  findOne(@Param() params): string {
    console.log(params.id);
    return `This action returns a #${params.id} cat`;
  }
}
```



### Observações

Por fim, sobre o sistema de roteamento, alguns pontos são importantes serem destacados:
* Quando não é fornecido qualquer prefixo de rota (independente do local), o NestJS assume como padrão o valor `""` (vazio), não sendo considerado, portanto, para composição da rota completa;
* Os prefixos da rota podem ser compostos, por exemplo `cats/adopted`;
* O nome dos _controllers_ e métodos não possuem qualquer relação com a nomenclatura dos prefixos. De maneira geral, os prefixos apenas mapeiam os _controllers_ e métodos como uma espécie de alias no contexto de requisições HTTP.

Esquema de formação das rotas:

XXXXXXXXXXXXX


## Acesso às informações da requisição

Requisições geralmente envolve o envio de dados por parte do cliente, seja na própria URL ou no corpo (`body`) da requisição. O NestJS fornece diversas anotações para recuperar tais informações, sendo as mais usuais:

* `@Param(key?: string)` - Possibilita o acesso aos parâmetros da requisição, ou seja, as informações associadas na rota;
* `@Body(key?: string)` - Possibilita o acesso às informações enviadas no corpo da requisição, em geral com o método POST ou PUT;
* `@Query(key?: string)` - Possibilita o acesso aos dados complementares da URL, ou seja as informações após o ponto de interrogação `?`;
* `@Ip()` - Possibilita o acesso ao endereço IP do usuário que fez a requisição.

O uso dessas anotações devem estar associadas aos parâmetros do método do _controller_. Exemplo:

```
@Controller('cats')
export class CatsController {
  @Get(':id')
  find(@Param('id') id: string): string {
    return 'This action returns a specific cat';
  }
}
```

As anotações `@Body()`, `@Param()` e `@Query()`, como visto acima, podem receber um parâmetro, o qual identifica qual é a informação específica a ser retornada. Caso o parâmetro não seja fornecido, as anotações retornarão o objeto completo associado ao contexto de cada uma.



## Observações

Para maiores informações, consulte a [documentação oficial](https://docs.nestjs.com/controllers).



# Validação de dados






# _Services_



# Persistência de dados