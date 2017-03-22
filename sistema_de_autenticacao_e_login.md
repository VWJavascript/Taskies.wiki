# Sistema de autenticação e login

O que faremos agora é inserir novos usuários e fazer com que eles recuperem seus respectivos dados quando fizerem o login. Isto é, que acessem apenas os dados de suas próprias contas.

Na nossa aplicação final temos um menu que serve para entrar e sair da nossa aplicação. Este aqui:

![image](https://cloud.githubusercontent.com/assets/14116020/24181845/76ab40d2-0e9c-11e7-9145-d7ba9fa1e894.png)

Esse modelo de Menu nós já encontramos pronto em um plugin do Meteor. Para poder utilizá-lo basta instalar o plugin necessário. Para fazer isso vamos no terminal e escrevemos, meteor add accounts-base, que é um plugin básico para contas. Ele vai baixar esse plugin:

![image](https://cloud.githubusercontent.com/assets/14116020/24181851/7f516fea-0e9c-11e7-9063-4002cdd23aa0.png)

Agora, vamos baixar outro plugin, que serve para as senhas. Acrescentamos meteor add accounts-password. Fazemos a mesma coisa e aguardamos ele baixar:

![image](https://cloud.githubusercontent.com/assets/14116020/24181854/88512ad6-0e9c-11e7-995e-12cde2915392.png)

Adicionaremos um último pluging, que servirá para deixar nosso site mais bonito. Escreveremos meteor add ian:accounts-ui-bootstrap-3.

![image](https://cloud.githubusercontent.com/assets/14116020/24181860/913eeb7e-0e9c-11e7-9c89-148231cbdb83.png)

Vamos na sublime, na aba "index.html" e colocamos nosso componente {{> loginButtons}}.

![image](https://cloud.githubusercontent.com/assets/14116020/24181864/997c55ba-0e9c-11e7-9127-31bc91832d13.png)

Vamos dar um refrash e ver o que acontece:

![image](https://cloud.githubusercontent.com/assets/14116020/24181866/a1f31e5e-0e9c-11e7-98e2-2326787aa1bf.png)


Essa parte está toda funcionando e resta, apenas, que nossa aplicação se comporte de acordo. Por exemplo, nossa aplicação não pode mostrar a lista de um usuário "deslogado" para outro usuário que está "logado".

Para isso vamos voltar na aba index.html e acrescentamos, acima de {{> novo}}, o seguinte: {{#if currentUser}}. Caso o usuário não esteja logado, podemos acrescentar uma mensagem, através do {{else}}, para que ele realize o "login" da aplicação. Digitamos {{else}} na linha de baixo de {{> lista}} e escreveremos a seguinte mensagem: "Você deve se logar primeiro". Ficaremos com:

![image](https://cloud.githubusercontent.com/assets/14116020/24181874/ac6aea9c-0e9c-11e7-80b5-7e7177d6c6bf.png)

Se formos na nossa página da web veremos que a mensagem está aparente. Também, conseguimos logar e deslogar da nossa single page.

![image](https://cloud.githubusercontent.com/assets/14116020/24181884/b536fef4-0e9c-11e7-9238-d0e0ef356efd.png)

Mas, para resolver o problema de um usuário que consegue, ainda, acessar os dados de outros usuários precisamos separar algumas coisas no nosso código.

Vamos ao arquivo "novo.js" e acrescentamos no Meteor.call um usuario e a tarefa a qual pertence o usuário, this.userId. O userId, nos fornece o Id do usuário que está logado. Teremos:

Meteor.call("adiciona", { nome: nome, usuario: this.userId } )

Agora, sempre que tivermos uma tarefa nova, salvaremos não apenas a tarefa como o usuário dela. A tarefa agora se compõe de "nome" e "usuário". Nossa tela ficará da seguinte maneira:

![image](https://cloud.githubusercontent.com/assets/14116020/24181892/be25176c-0e9c-11e7-8f3c-08f6dad4e29f.png)

Nossa próxima etapa é modificar o publish que está na startup.js. Como não tínhamos descriminado o que queríamos publicar, se deixarmos como ele está, todos os dados de outros usuário serão também exibidos. Queremos publicar, apenas, os dados que fazem sentido. Por isso acrescentamos que queremos apenas os dados do usuário, para isso completaremos os parênteses do Tarefa.find com usuario: this.userId e ficaremos com: return Tarefas.find({ usuario: this.userId }). Isso fará um filtro para que os dados sejam apenas os do usuário logado.

![image](https://cloud.githubusercontent.com/assets/14116020/24181899/c9b50d76-0e9c-11e7-9a49-2fc9c18b815a.png)

Temos que inserir também no methods.js que a tarefa que queremos ver é aquela que pertence ao usuário que está logado. Por isso, acrescentamos, abaixo de Tarefas.insert um usuario: this.userId. Agora, toda vez que ele for abrir a aplicação vai mostrar, o nome, a data e também o usuário que está logado e a sua respectiva lista de tarefas. Teremos:

![image](https://cloud.githubusercontent.com/assets/14116020/24181906/d2c5b0a0-0e9c-11e7-8e83-7810ac415c09.png)

O Mongo tem os dados de diversos alunos, mas ele só irá mostrar aqueles alunos que estiverem logados. Vamos ver o exemplo de dois usuários:

O Guilherme:

![image](https://cloud.githubusercontent.com/assets/14116020/24181912/dbb76df2-0e9c-11e7-9e42-6fb6d24eccbd.png)

E o Maurício:

![image](https://cloud.githubusercontent.com/assets/14116020/24181917/e46ff036-0e9c-11e7-9696-7e49722b531a.png)

Pronto, cada um tem seus dados particulares carregados, sem que outros usuários tenham acesso a isso.

O que fizemos foi pedir ao servidor que insira não apenas o nome da tarefa, mas também o usuário que é responsável por ela. E, além disso, o banco do cliente também vai mostrar apenas as tarefas do usuário logado, pois acrescentamos um Tarefa.find na aba lista.js.

Por fim, acrescentaremos apenas um usuario: this.userId no "methods.js", para que apenas o usuário que está logado possa remover as tarefas. Adicionamos isso apenas por uma questão de segurança.

Teremos:

![image](https://cloud.githubusercontent.com/assets/14116020/24181925/eda4d428-0e9c-11e7-932a-160a111ba8bd.png)