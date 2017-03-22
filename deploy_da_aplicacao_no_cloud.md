# Deploy da aplicação no cloud

Chegamos ao final desse curso com a parte mais fácil dele. Subir nossa aplicação na Internet.
O Meteor tem, além do frame o cloud, então, subir uma aplicação na internet é bastante simples. Acessamos a página www.meteor.com e realizamos um cadastro, podemos fazer isso através do Create acount.

Após criar o usuário, você já poderá acessar o site e começar a subir a aplicação.

Basta ir no console e escrever meteor deploy e a url que você deseja ter na sua single page, usaremos aqui: meu taskie.meteor.com. Digitaremos meteor deploy meutaskie.meteor.com.

Ele vai pedir o e-mail com o qual você tenha se cadastrado e também a senha que você utilizou. Basta dar um "Enter" e ele irá subir a aplicação com tudo o que for necessário, como o plugin, o Mongo e etc.

Teremos o seguinte no terminal:

![image](https://cloud.githubusercontent.com/assets/14116020/24182102/3ad70c6a-0e9e-11e7-8f0e-25dee66c277a.png)

Vamos pegar o endereço que aparece no nosso terminal e colocá-lo no browser para ver como está a nossa aplicação. Entraremos no site que definimos como landing page do projeto

Agora, temos que fazer o Login para acessar nossa aplicação. Repare que o componente do login é bastante sofisticado, se criarmos uma conta, ele possui inclusive uma validação para o tamanho da senha.

Depois de entrarmos na aplicação veremos que ela estará funcionando perfeitamente!

![image](https://cloud.githubusercontent.com/assets/14116020/24182107/4556c4f0-0e9e-11e7-8be5-84bb2e747fc8.png)
