O objetivo deste sistema de comunicação é criar uma plataforma de chat que facilite o diálogo entre duas pessoas, permitindo apenas mensagens de texto. O sistema será utilizado de forma contínua no dia a dia, garantindo um nível de segurança através de um sistema de login e senha única para cada tipo de usuário. Será necessária a autenticação de email e senha para evitar confusões entre usuários com nomes idênticos ou semelhantes.

O meio de comunicação utilizado pelo sistema será uma rede local, com as informações de cada usuário e conversa sendo armazenadas em um banco de dados.

Para proporcionar uma experiência de usuário aprimorada, será implementada a possibilidade de alterar o tema de fundo da aplicação. Além disso, os usuários poderão realizar alterações em seus perfis, incluindo o nome de usuário, senha e imagem de perfil.

Será necessário também implementar um sistema que permita adicionar usuários diferentes a uma lista de amigos, possibilitando a comunicação entre eles posteriormente.

## [Principais Requisitos](#principais-requisitos)

- Criação de uma plataforma de chat para diálogo entre duas pessoas.
- Suporte apenas a mensagens de texto.
- Utilização contínua no dia a dia.
- Sistema de login com autenticação de email e senha.
- Implementação de um banco de dados para armazenar informações de usuários e conversas.
- Possibilidade de alterar o tema de fundo da aplicação.
- Opção para modificar o perfil do usuário, incluindo nome de usuário, senha e imagem de perfil.
- Sistema de lista de amigos para adicionar usuários diferentes e permitir a comunicação entre eles.
<br><br><br><br>

## [Requisitos não funcionais do Sistema](#requisitos-não-funcionais-do-sistema)

Os requisitos não funcionais do sistema descrevem aspectos relacionados à utilização, desempenho, segurança, escalabilidade e outras funcionalidades não funcionais.

### Requisito RNF01 - Utilização
O sistema proposto foi desenvolvido para sistemas operacionais Windows 10, utilizando a linguagem de programação C# e aproveitando a interação dessa linguagem com o sistema operacional. Para utilizar o sistema, é necessário ter instalada a versão 7.0.0 do framework .NET.

### Requisito RNF02 - Desempenho
O sistema deve ser capaz de processar e exibir mensagens de forma rápida e eficiente, proporcionando uma experiência de chat fluida, mesmo com alto volume de mensagens ou usuários simultâneos.

### Requisito RNF03 - Segurança
O sistema deve garantir a segurança das contas de todos os usuários cadastrados, utilizando criptografia para proteger as senhas armazenadas no banco de dados.

### Requisito RNF04 - Escalabilidade
O sistema deve ser capaz de lidar com o crescimento do número de usuários e volume de mensagens sem comprometer o desempenho. Deve ser possível adicionar recursos adicionais, como servidores ou capacidade de armazenamento, para atender às demandas crescentes do sistema.
<br><br><br><br>

## [Requisitos Funcionais do Sistema](#requisitos-funcionais-do-sistema)

Nesta seção, serão descritas as funcionalidades completas do sistema para auxiliar no desenvolvimento. Será feita uma distribuição em camadas das classes do sistema, facilitando o entendimento global do sistema.

A imagem abaixo representa a estrutura da pasta Model, que abrigará as classes a serem desenvolvidas no projeto, contribuindo para o alcance dos objetivos propostos.

![Model](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/Pasta%20Model%20com%20Classes.png)
<br><br>
A próxima imagem representa a estrutura da pasta Control, que abriga o UsuarioController que faz conexão direta com o banco de dados para criar, salvar e alterar dados.

![Control](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/Pasta%20Control%20com%20UsuarioController.png)
<br><br>
A próxima imagem representa a estrutura da pasta View, que abriga os formulários que criam as interfaces gráficas do projeto, além também de compor a estrutura backend do código para cada campo que o usuário interagir.

![View](https://github.com/ChavesSWDev/ChatOn2/blob/master/Imagens/Pasta%20View%20com%20Forms.png)