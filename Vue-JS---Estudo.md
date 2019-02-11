## Vue JS

Projeto criado usando o Vue CLI

- ### Introdução

Framework criado para construção de componentes reutilizáveis, bastante usado para Single Page Applications;
Possui um core muito pequeno, aproximadamente 17kb;
Utiliza DOM virtual para realizar a transformações no DOM;
Baseado em dois grandes frameworks (Angular e React);

- ### Estrutura

Utiliza Babel e WebPack para realizar transpilação do código para ES5 com o objetivo de garantir a compatibilidade com navegadores mais antigos;

- ### Criando, configurando e executando

Para criar o projeto, foi utilizado o vue-cli, que auxilia a criação de projeto com base em alguns templates pré-existentes. Para esse projeto, foi utilizado o webpack-simple.
```
./vue init webpack-simple diretorio_do_projeto
```

**PS**: Como não foi exportado o vue-cli para ser acessado em qualquer lugar, esse comando só funcionará na pasta no qual foi instalado: 
```
/usr/local/Cellar/node/11.8.0/lib/node_modules/vue-cli/bin
```  

Antes de rodar o projeto, é preciso baixar todas as dependências existentes no package.json. Para isso usa-se o seguinte comando: 
```
npm install
```

Após isso, pode-se iniciar o projeto executando o seguinte comando na pasta do projeto:
```
npm run dev
```

- ### Utilização do Single File Template (SFT)

Pode ser compreendido como um módulo que encasula componentes;
Para reutilizá-lo será necessário usar a instrução "export default" no arquivo. Após isso, basta importá-lo em outros módulos;

Arquivo dividido em três grandes blocos:
 - template (apresentação);
```
PS: uma das exigências do template é que ele só aceita uma única tag dentro dele, ou seja, caso queira colocar várias coisas dentro do template, essas marcações devem está encapsuladas dentro de uma tag-container (div, por exemplo);
```
 - script (comportamento e dados)
 - style (estilo da apresentação)


- ### Global View Object

Objetos especiais do core Vue JS;
Para importarmos o Vue nos nossos módulos, devemos utilizar um objeto global disponível através do arquivo 'vue', localizado na pasta 'node_modules';


- ### View Instances e Renderização de Template

View Instance é uma espécie de ponte entre o componente e a view(index.html, por exemplo);
Dois parâmetros importantes:
 -- el: recebe o seletor do objeto que deverá ser substituído;
 -- render: componente que deverá ser renderizado (SFT).


- ### Interpolação e data binding

Através da sintaxe especial {{}} podemos criar lacunas no nosso template para serem preenchidas durante a execução do código. Essas informação serão preenchidas através da função 'data', no script do nosso Single File Template;

Dentro dessas lacunas vão variáveis que são mapeadas e alteradas com base no retorno da função 'data';
Esse conjunto de informação é chamado de 'interpolação';

O objetivo da interpolação é criar um relacionamento direto entre o dado origem e o resultado final;
Essa associação é chamada de 'data binding';

PS1: Uma das regras da interpolação é: os dados SEMPRE fluem da origem para o template, nunca o contrário;
Esse relacionamento cria um vínculo conhecido 'Live Reloading'. Isso significa que qualquer alteração realizada no data resultará numa alteração da view sem precisar dar refresh no navegador;

PS2: O Live Reloading só funcionará se o servidor que hospeda a aplicação suportar isso;

- ### Diretiva v-bind (dataBinding [data -> view])

Dentro de atributos não pode fazer interpolação. Para resolver esse cenário, deve-se usar a diretiva 'v-bind';
 - EX: v-bind:src= foto.url
Essa diretiva é responsável por fazer essa conversão para o navegador;

Outra forma usar essa diretiva é usando apenas o : antes do atributo;
 - EX: :src= foto.url

- ### Diretiva v-for

Diretiva usada para realizar iteração em arrays e listas;

- EX: <li v:for= "foto of fotos"><img :src=foto.url :alt=foto.descricao <li>
No exemplo acima, pra cada foto que o array fotos tiver, uma nova tag li será criada;

PS: O v-for pode ser usado tanto com 'of' quanto com 'in';


- ### Vue-Resource

Componente Vue que tem como objetivo prover serviço de requisição HTTP. 

Esse componente não é importado junto com o Vue. 

- ### Instalação: npm install vue-resource@1.0.3 --save
PS: o '--save' serve para registrar essa dependencia como dependencia do projeto no arquivo package.json;

- ### Registro na aplicação
Necessário importar a dependência:
```
	import VueResource from 'vue-resource';
```
O comando acima indica que está sendo instanciada uma variável chamada 'VueResource' que está contida no arquivo 'vue-resource';

Além disso, será necessário dizer para o objeto global Vue que ele deve usar esse objeto VueResource;

Para isso, usa-se o seguinte trecho de código: Vue.use(VueResource)


- ### Lifecyle Hooks

Representa o ciclo de vida dos componentes;

Para ter acesso à esses ciclos, existem funções que podem ser chamadas para executar algo em determinada situação.
- EX: created, beforeCreate, mounted, updated, etc
PS: Mais funções podem ser vistas no site https://vuejs.org/v2/api/#Options-Lifecycle-Hooks.


- ### Vue-Resource: $http	

Essa variável permite acessar métodos do protocolo HTTP para realizar chamadas ao servidores.

As chamadas aos GET retornam processas(promises) no qual é possível acessar as informações através do método 'then';

Nesse método é possível extrair os dados retornados usando o método 'json';

O método JSON retorna outra 'promise' no qual é possível extrair os dados usando novamente a função 'then';


- ### Shared Components

Por convenção, todo componente deve ser colocado na pasta 'components', dentro da pasta 'src';

- ### Importação do Componente
Um componente é importado utilizando os seguintes comandos:
``` 
import ComponenteXYZ from './caminho_ate_a_pasta_do_componente/Componente.vue'
```

Para configurar o componente para ser usado no HTML é necessário usar o seguinte comando dentro do exporter;
```
components: {
		'componenteXYZ' : ComponenteXYZ
	}
```
- ### Passagem de parâmetro
Para passar um parâmetro para um componente, é necessário configurar no 'export' do componente a propriedade 'props', que recebe um array de String. Esses valores são os atributos que o componente aceita e podem ser usados na interpolação do HTML. Segue abaixo exemplo de declaração de parâmetros:
``` ### props: ['atributo_1', 'atributo_2'] ```


- ### Slot - Passagem de conteúdo
Quando o componente é incluído no HTML, o que está dentro da marcação some porque o framework sibstitui a tag pelo que está descrito no componente;

Para passar conteúdo que está dentro da tag para o componente, deve-se usar uma tag específica chamada 'slot' no componente;

Essa tag indica que o conteúdo que está entre as demarcações da tag do componente deverá ser enviada e incluída no mesmo;


- ### Named Slot
Usado para enviar mais de um slot para o componente;
No componente é colocado um 'name' para o slot e, na marcação é indicado em qual slot aquele conteúdo deverá ser incluído;
EX: 
```
	<slot name="cabecalho"></slot> --componente
	<div slot="cabecalho"></div>   --marcação onde o componente é usado
```
Caso não seja nomeado, a informação será adicionada ao slot padrão, se houver;


- ### Escopo do style
Por padrão, ao colocar um estilo aos componentes, todas as tags e marcações da aplicação que se encaixarem no contexto serão atingidas;

Para mander o escopo dos estilos somente para o componente é necessário adicionar a propriedade 'scoped' dentro da tag style. Com isso, apenas esse componente será afetado.


- ### Diretiva v-on (dataBinding [view -> data])

Diretiva do VueJS que possibilita combinar com ações das marcações para realizar algo.

EX: ```<input type="search" v-on:input="filtro = $event.target.value" >```

Outra forma usar essa diretiva é usando apenas o '@' antes do atributo;

EX: ```<input type="search" @input="filtro = $event.target.value" >```

Nesse exemplo, toda vez que o evento 'input' for realizado, o Vue irá pegar o conteúdo do elemento no qual o evento está sendo realizado e colocará o valor dele na variável 'filtro'. Essa variável está declarada na função 'data'.
- ### Explicando expressão '$event.target.value'
- - ### $event: objeto especial do VueJS que nos permite acessar eventos do objeto em questão;
- - ### $event.target: através dessa instrução, conseguimos ter acesso ao objeto em si e às variáveis e atributos nele existente;
- - ### $event.target.value: temos acesso ao valor contido nesse objeto naquele exat momento.

Essa diretiva também é responsável por realizar o data-binding entre a view e os dados. Com isso, é possível atualizar os dados com base em informações orinundas do usuario(tela).


- ### Computed Property

O VueJS disponibiliza uma propriedade para se computar/processar algo em tempo de execução. Essa propriedade é o 'computed';
EX: 
```
    components: {...}, 
    computed: {...}
```
Nela é possível declarar funções que podem ser acessadas como atributos normais.
EX: 
```
   <li v-for="foto of fotosComFiltro"> --na view
   computed: { fotosComFiltro() {...} } --no export
```

Assim como nas demais propriedades do export, dentro do computed é possível usar o 'this' para acessar os dados retornados pelo data(). Essa mágica é disponibilizada pelo VueJS para facilitar a vida do desenvolvedor.

- ### Diretiva v-show

Permite exibir ou não uma marcação com base no boolean passado como parâmetro;
PS: NÃO é possível usar essa diretiva na tag 'slot';


- ### Vue Router

Esse componente não é importado junto com o Vue. 

-- Instalação: ```npm install vue-router@2.1.1 --save```
PS: o '--save' serve para registrar essa dependencia como dependencia do projeto no arquivo package.json;

Usa-se o '#' para evitar que o browser realize uma requisição servidor. Com esse caracter, o browser não interpreta a URL como uma requisição válida.

- ### Criação das rotas
É importante separar a criação das rotas em um arquivo separado;

No arquivo de rotas, será necessário importar os arquivos que farão parte das rotas a serem executadas;

No main.js é necessário importar o arquivo de rotas gerado, criar uma instância do VueRouter com esse import e adicioná-lo à instância do Vue, na propriedade router'.

Para evitar que a URl tenha o caracter '#', basta configurar a instância do VueRouter com a propriedade 'mode: history';

- ### Diretiva router-view
Essa diretiva é responsável por indicar em que lugar o template da rota selecionada irá ser carregado.

- ### Diretiva router-link
Essa diretiva é responsável por realizar a navegeção entre as aplicações sem precisar recarregar a página, premissa do SPA.


- ### Methods Properties
Nessa propriedade é possível criar métodos de ação e utilizá-la nos componentes criados e elementos nativos de uma página HTML.
EX: ```methods: {...}```

- ### Comunicação elementos pai e filho

- ### Eventos customizados no componente
É possível receber uma ação do componente pai e passar essa ação para o filho;

Como exemplo, podemos colocar que o filho é um botão genérico que receberá uma ação vinda do pai;

No filho, é possível configurar a propriedade 'method' com uma função que será chamada pelo click do botão;

Nessa função, é necessário utilizar o '$emit' do componente(acessado através do 'this') para disponibilizar um parâmetro para ser usado no elemento pai que receberá a função a ser chamada;

EX: 
```@click="disparaAcao()"``` --> ação no filho (botão)
```this.$emit('botaoAtivado');``` --> parâmetro disponível no filho, dentro do método 'disparaAcao'
```@botaoAtivado="remove(foto)"``` --> parâmetro chamado no pai ao invocar o componente do filho, passando a função que deverá ser executada;

PS: Caso deseje que a filho retorne algo para o pai, pode-se fazer isso passando um segundo parâmetro junto ao 'this.$emit'. Para recuperar essa informação no pai, basta colocar um padrâmetro para receber esse dado;

Ex: 
```this.$emit('botaoAtivado', 'dado para retorno')``` --> componente filho

```@botaoAtivado="remove($event, foto)``` --> recendo o dado no pai ($event é o responsável por receber o parâmetro de retorno). 
PS: verificar o porquê do retorno vir na primeira posição;
```remove($event, foto) {...}``` --> função a ser chamada no componente, existente no elemento pai;

-- ### Envio de parâmetros 

Prestar atenção na passagem de parâmetro para o componente, pois o Vue envia os dados por padrão como String;
Para passar tipos específico deve-se fazer o data-binding da informação. Com isso, o Vue irá interpretar os valores passados e transcrever a informação para o componente;


- ### Validação

É possível fazer validações nas propriedades dos componentes através de configurações passadas pelo na própria propriedade;
EX:
``` 
props: {
       tipo: {
           type: String, 
           required: true
       }
   }
```