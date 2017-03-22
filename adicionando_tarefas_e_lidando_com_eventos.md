# Adicionando tarefas e lidando com eventos

Falta inserir um formulário para agregarmos novas tarefas a nossa lista, até agora já conseguimos que ela tenha a seguinte aparência:

![image](https://cloud.githubusercontent.com/assets/14116020/24180830/fa612ede-0e95-11e7-907c-bf0e111ddd91.png)

Lembrando que, quando pensamos em uma single page aplication, temos que pensar em componentes.

Para inserir um formulário na nossa página temos que criar no sublime um arquivo novo, assim, separamos esse componente dos demais. Criamos um novo arquivo, na pasta "novo" e salvaremos como "novo.html". Digitaremos para inserir seu nome o seguinte: template nome="novo". Lembrando de fechar o template.

Vamos acrescentar na linha de baixo do que acabamos de escrever as classes do bootstrap. Vamos inserir um código diferente em cada linha um div class="row", div class="col-sx-12", form , div class="form-group", label for="tarefa">Tarefa", input type="text" id="tarefa" class="form-control", placeholder="Sua tarefa aqui". E fecharemos esse formulário com o div.

Na próxima linha, criaremos um formulário para o botão, digitaremos div class="form-group" e acrescentaremos o botão através do button class="btn btn-sucess btn-block">Novatarefa! e fechamos o botão.

![image](https://cloud.githubusercontent.com/assets/14116020/24180841/0490e804-0e96-11e7-9da0-cea849224d14.png)

Temos que inserir nosso novo template na index.html, digitaremos {{> novo}}, na linha de cima da {{>lista}}.

Teremos:

![image](https://cloud.githubusercontent.com/assets/14116020/24180847/0da77822-0e96-11e7-8139-a654144b3d85.png)

Se rodarmos a aplicação veremos que temos agora um campo para acrescentar a tarefa e também um botão, mas ele ainda não possui funcionalidade.

Todo javascript de um template, fica no javascript. Vamos no sublime para criar um novo arquivo, o "novo.js".

Como queremos lidar com os eventos do nosso template, vamos utilizar o events para tratar o uso do botão. Digitaremos Template.novo.events. Vamos passar para ele, na linha de baixo, a expressão do que ele tem que capturar, por exemplo, "submit form", ou, poderia ser, "clique do formulário". Isso é você quem decide. Digitaremos a função e essa função, por sua vez, recebe duas coisas, "e" que é disparado e o "template", que é a classe. Teremos "submit form: function(e, template)".

Acrescentamos também um e.preventDefault, do javascript, uma vez que o o formulário não pode ser submetido de verdade, quem tem que tratar isso é o Meteor.

Na próxima linha acrescentamos um var input = $("#tarefa"), que servirá para pegar a tarefa. Agora, pegaremos o "nome", var nome = input.val(), este é um código do jQuery.

Na próxima linha vamos providenciar para que isso seja inserido no banco. Vamos digitar um insert e passaremos o registro para ele. Teremos Tarefas.insert ({nome: nome, data: new date()}). Por fim, acrescentaremos algo para limpar esse input, isto é, para que ele fique vazio, senão, o conteúdo não será alterado. Teremos, input.val("").

![image](https://cloud.githubusercontent.com/assets/14116020/24180853/1844c776-0e96-11e7-9382-886855e885a4.png)

Vamos pensar, rapidamente, o que aconteceu. O "tarefas.js" não está nem no "client", nem no "server". Ele está no "models". Isso quer dizer que ele pertence a ambos, então, quando pedimos para inserir no cliente, ele foi também no banco do servidos. E isso é extremamente prático.
