# [Diagrama de Classes do Projeto](#diagrama-de-classes-do-projeto)

| ![Imagem 1](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/ClasseMessage.png) | ![Imagem 2](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/ClasseUsuarios.png) | ![Imagem 3](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/ClasseChat.png) |
| --- | --- | --- |

<br><br>

### As classes

Essas imagens acima exemplificam a estrutura das classes que irão se comunicar entre si para criarem relação no sistema que será desenvolvido, com a interação mútua dessas classes, será possível que um usuário se cadastre no sistema, faça login, edite seu perfil, adicione amigos e converse com os amigos em um chat.
<br><br>

### Classe Message

A classe Message será a classe que irá comportar as mensagens enviadas de cada usuário, ou seja cada chat tem 2 usuários conversando, então essa classe será responsável por intermediar essas mensagens, salvando os dados dela e posteriormente tendo relação com o UsuarioController para enviar os dados ao banco de dados. Cada mensagem tem seu ID único e próprio, o ID do usuário que está enviando ela, o Usuário que está enviando ela, o conteúdo da mensagem e o horário em que a mensagem foi enviada.
<br><br>

### Classe Chat

A classe Chat será a classe que vai criar um chat entre dois usuários quando eles se tornarem amigos mútuos, essa classe cria um chat entre dois usuários com as seguintes categorias: Cada chat tem seu ID único entre 2 usuários, o ID dos dois participantes, os dados dos dois participantes, e uma lista de mensagem contendo a mensagem que cada participante enviou na conversa, fazendo uma relação com a classe anterior, a classe Message.
<br><br>

### Classe Usuarios

A classe Usuarios é a mais importante, pois é dela que são criados os dados de cada usuário, como nome, email, senha entre outros. Essa classe vai ser a mais importante, pois é com ela que as outras duas classes descritas acima irão funcionar, pois cada usuário tem sua própria interação, e por meio dela tudo irá funcionar.