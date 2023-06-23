# [A Modelagem foi dividida em 4 tabelas](#a-modelagem-foi-dividida-em-4-tabelas)

| ![Imagem 1](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/USUARIOS.png) |
| --- |

A classe Usuários é a classe principal que irá armazenar o Login, Email, Nome de Usuário, Senha, Imagem de Perfil, Lista de Amigos, Pedidos de Amizade e Chat para cada amigo. Aqui é definido a junção das 3 principais classes para fazer com que o programa de fato funcione como fora planejado e documentado. 
No momento de Construção do Banco com todos os relacionamentos das classes, irá ser produzido a imagem acima, e logo abaixo será explicado o motivo pelo qual ela parece diferente da descrição aqui mencionada.

<br><br>

| ![Imagem 2](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/CHAT.png) |
| --- |

A classe Chat é a classe que contém o seu próprio ID e o ID dos dois usuários que estão conversando entre si, além de armazenar uma lista de mensagens de cada usuário dentro dela mesma, facilitando a leitura e recuperação da conversa quando um usuário migra de uma conversa para outra.

<br><br>

| ![Imagem 3](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/MESSAGE.png) |
| --- |

A classe Message é uma classe que possui um ID próprio para cada mensagem, armazenando o usuário que enviou a determinada mensagem, o conteúdo dela, o horário que foi mandado e o ID do chat que essa mensagem foi enviada.

<br><br>

| ![Imagem 4](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/USUARIOSUSUARIOS.png) |
| --- |

A classe UsuariosUsuarios é uma classe que armazena o o ID do alvo do pedido de amizade e o ID do solicitante do pedido de amizade, e somente apenas após o solicitado aceitar o pedido de amizade, será criado o chat para ambos e armazenar ele no banco de dados para poderem conversar futuramente.

<br><br><br><br><br>

## O armazenamento do banco de dados foi feito da seguinte forma:

| ![Imagem 5](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/BANCOCOMPLETO.png) |
| --- |

Todas as tabelas se relacionam com a tabela Usuario, pois é ela quem faz com que as demais tabelas sejam utilizadas, ou seja um único usuário pode ter vários amigos, que pode ter várias conversas, que pode ter mandando diversas mensagens para diferentes chats com diferentes usuários, contendo vários pedidos de amizades aceitos ou negados criando assim uma conversação entre todas as tabelas por conta como foi desenvolvida as classes e seus relacionamentos.