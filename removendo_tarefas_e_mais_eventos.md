# Removendo tarefas e mais eventos

Já conseguimos introduzir tarefas em nossa lista. Bom, vamos, agora, continuar alterando os eventos. Pois, queremos introduzir um comportamento em nosso botão de "Excluir".

Para isso, vamos no componente "lista.js". Acrescentaremos Template.lista.events, assim como fizemos para adicionar um comportamento no botão novo. Na próxima linha, acrescentamos o comportamento "click button : function(e, template)" e damos um enter para que na outra linha digitemos o var tarefa = this. O MeteorJs sabe que o this é a tarefa.

Agora, com a tarefa já definida, podemos acrescentar um Tarefas.remove e definir o que queremos remover, passando o id.

O Mongo já nos providencia o id, automaticamente, isto é, ele fornece o id a partir de vários códigos.

![image](https://cloud.githubusercontent.com/assets/14116020/24181046/567f6da6-0e97-11e7-9fc3-fab9a8dc2cdb.png)

A nós cabe apenas acrescentar id : tarefa._id. Simples assim, teremos o seguinte, Tarefas.remove({_id : tarefa._id }). Ficaremos com:

![image](https://cloud.githubusercontent.com/assets/14116020/24181051/5f723d58-0e97-11e7-99a1-8bfa28de0343.png)

Se formos na nossa página poderemos deletar e acrescentar as tarefas quantas vezes quisermos. A programação reativa segue funcionando, deletamos do banco e ele atualiza a lista automaticamente.