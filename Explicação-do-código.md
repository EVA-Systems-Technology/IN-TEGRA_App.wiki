# Estrutura do aplicativo

<img width="232" height="958" alt="image" src="https://github.com/user-attachments/assets/91e02443-7268-498e-a662-fa1f7ad0e0a2" />


## Server.js

Exemplo Visual:

<img width="676" height="859" alt="image" src="https://github.com/user-attachments/assets/f8ca0507-3081-4be6-923e-8a4d40ae773b" />


O arquivo server.js atua como o API da aplicação, sendo o responsável por estabelecer a conexão entre o banco de dados MySQL e o aplicativo. Ele configura o ambiente utilizando o framework Express e define as permissões de acesso via CORS. Seu endpoint /produtos, opera de forma que quando solicitado sem parâmetros, entrega o catálogo completo para a tela inicial, quando recebe filtros de categoria e exclusão, processa uma busca otimizada para a tela de detalhes.

## Apiservice.dart

Exemplo Visual:

<img width="718" height="834" alt="image" src="https://github.com/user-attachments/assets/dd54a352-a643-4a8d-8de9-eb7f56ffc503" />


O arquivo apiservice.dart atua como a camada de serviço do app, ele centraliza a logica de comunicação com a API. Sua principal função é isolar as requisições de rede das interfaces de usuário, fazendo com que as telas não precisem lidar diretamente com URLs ou tratamento de JSON. Ela oferece dois métodos estáticos principais: fetchProdutos, que realiza uma requisição para obter o catálogo completo utilizado na tela inicial, e fetchRelatedProdutos, que constrói dinamicamente uma URL com parâmetros de consulta permitindo buscar de forma otimizada apenas os produtos relacionados para a tela de detalhes. Ambos os métodos processam a resposta do servidor, convertendo os dados JSON em listas de objetos Produto seguros para uso na aplicação.


## Appbar.dart

Exemplo Visual:

<img width="925" height="686" alt="image" src="https://github.com/user-attachments/assets/c91923b7-777e-4704-89a2-b5de251c069d" />

O arquivo appbar.dart é responsável pela criação da appBar da aplicação, ele foi criado como um widget modular para evitar que o codigo da appbar tivesse que ser refeito em todas as paginas da aplicação.

## Appfooter.dart

Exemplo Visual:

<img width="569" height="873" alt="image" src="https://github.com/user-attachments/assets/65719382-bd3f-4146-8617-13413a7f79e3" /> 
<img width="861" height="872" alt="image" src="https://github.com/user-attachments/assets/e0f12f79-5cfd-4e7e-bc08-1d331769a5ca" />


É responsável por criar o rodapé do aplicativo, estruturando as informações institucionais de forma organizada, ele é construído sobre um contêiner principal com fundo estilizado e bordas arredondadas, onde são agrupados os dados de contato (e-mail e telefone) à esquerda e os ícones de redes sociais à direita, utilizando uma disposição em linha para otimizar o espaço horizontal. Além disso, o arquivo implementa o uso de imagens dentro de botões, permitindo que ícones personalizados sejam utilizados.


## Drawer.dart

Exemplo Visual:

<img width="685" height="856" alt="image" src="https://github.com/user-attachments/assets/c2daff24-73b6-484e-b243-43bec88771bf" />

O arquivo drawer.dart implementa o menu de navegação lateral da aplicação. Ele foi construído como um widget modular, o que permite sua reutilização em qualquer tela que necessite de navegação global. A estrutura baseia-se em uma ListView, prevenindo problemas de layout em dispositivos com telas menores. O menu possui um cabeçalho que destaca o nome da aplicação e segue com itens de navegação interativos ListTile. A lógica de navegação foi programada para fechar o menu automaticamente ao selecionar uma opção, antes de redirecionar o usuário para a rota de destino desejada, utilizando o sistema de rotas nomeadas para manter o desacoplamento entre as telas.

## Product_Card.dart

Exemplo Visual:

<img width="745" height="876" alt="image" src="https://github.com/user-attachments/assets/0abb7e9e-a435-4b3f-a9b7-6f17ee8c2fcd" />
<img width="755" height="760" alt="image" src="https://github.com/user-attachments/assets/e1575afc-4445-4060-bcce-b27d4cb5f2a0" />

Ele define o widget responsável por exibir os cards de produto em listas e grades. Ele recebe um objeto Produto como parâmetro e constrói uma representação visual que inclui a imagem do item, o nome e o preço formatado. A estrutura utiliza um Container com decoração personalizada para aplicar bordas arredondadas e sombras sutis, garantindo uma aparência de "cartão" elevado. A imagem é carregada a partir dos assets locais usando o caminho fornecido pelo modelo de dados e é ajustada para cobrir o espaço disponível, com um tratamento de erro integrado que exibe um ícone alternativo caso o arquivo não seja encontrado.


## Main.dart

Exemplo Visual:

<img width="802" height="771" alt="image" src="https://github.com/user-attachments/assets/76fe0d09-f0ff-42b5-bfb6-b50ab9795c98" />

O arquivo main.dart serve como o ponto de entrada da aplicação Flutter, sendo responsável por inicializar a árvore de widgets através da função main e definir as configurações globais do sistema dentro do widget raiz MainApp. este arquivo centraliza a arquitetura de navegação através do sistema de Rotas Nomeadas. Ele define o mapa de rotas da aplicação, associando identificadores de texto (como '/home') às suas respectivas telas.

## Page_home.dart

Exemplo Visual: 

<img width="778" height="869" alt="image" src="https://github.com/user-attachments/assets/58d0ceb7-ceec-47a2-a60c-37317b3d5804" />* 
<img width="912" height="873" alt="image" src="https://github.com/user-attachments/assets/34fad0cb-2ae0-49eb-b1a6-d742e6cecf1f" />
<img width="890" height="778" alt="image" src="https://github.com/user-attachments/assets/9fe32ffa-d267-48ab-8f53-39bf5cb6c3e7" />

O arquivo page_home.dart define a tela principal da aplicação. Ela é implementada como um StatefulWidget, pois necessita gerenciar estados dinâmicos como o texto da busca e a lista de produtos filtrados. Ao ser inicializada, a tela dispara imediatamente uma requisição à API para carregar o catálogo completo, garantindo que os dados estejam disponíveis o mais rápido possível.

A interface é construída dentro de um SingleChildScrollView, o que permite que toda a página role verticalmente como uma unidade coesa. Ela possui um sistema de pesquisa, um campo de texto que monitora a digitação do usuário e, a cada caractere, atualiza o estado da aplicação para filtrar a lista de produtos diretamente na memória do dispositivo. Essa filtragem proporciona uma experiência de busca instantânea, sem latência de rede. A lista resultante é exibida em um GridView que se adapta ao conteúdo, utilizando widgets modulares ProductCard que são clicáveis, conduzindo o usuário à tela de detalhes do produto selecionado. Além disso, a tela integra um RefreshIndicator, permitindo atualizar os dados com um gesto de "puxar para baixo", e finaliza a rolagem com o componente institucional IntegraFooter.

## Page_Produto.dart

Exemplo Visual:

<img width="661" height="872" alt="image" src="https://github.com/user-attachments/assets/33b1a2a5-a8d4-4e2a-8109-1574de203b17" />
<img width="802" height="850" alt="image" src="https://github.com/user-attachments/assets/79d93c14-43cc-47ec-b6b6-7976c40e31a8" />
<img width="766" height="795" alt="image" src="https://github.com/user-attachments/assets/3aa752bd-a602-4afb-bfdd-9caa35a1cc00" />
<img width="904" height="873" alt="image" src="https://github.com/user-attachments/assets/afc788bb-b87e-4397-8d96-fc18cec31025" />

Ele define a tela de detalhes, onde o usuário visualiza informações aprofundadas sobre um produto selecionado. Ela é implementada como um StatefulWidget, pois necessita realizar uma operação assíncrona adicional ao ser criada. A página recebe o objeto Produto principal como argumento em seu construtor e renderiza instantaneamente suas informações, garantindo uma navegação sem atrasos. A imagem é exibida em destaque sobre um fundo branco, enquanto os detalhes textuais são organizados em contêineres estilizado,

A principal função ocorre no método initState, onde é disparada uma requisição otimizada ao servidor para buscar produtos da mesma categoria, excluindo o item atual. O resultado dessa busca é gerenciado por um FutureBuilder, que exibe os itens relacionados em uma lista de rolagem horizontal ao final da página. Caso o usuário toque em um desses produtos sugeridos, o aplicativo substitui a tela atual pela nova, evitando o acúmulo desnecessário de telas na pilha de navegação e otimizando o uso de memória.

## Produto.dart

Exemplo Visual:

<img width="680" height="385" alt="image" src="https://github.com/user-attachments/assets/6c6c9141-63a4-4994-90fb-a1e5e7d18c26" />
<img width="814" height="609" alt="image" src="https://github.com/user-attachments/assets/ef4737cd-c330-494e-ae40-405c468c319f" />

Ele é responsável por definir estruturalmente o que compõe um produto, garantindo que informações como nome, preço e estoque sejam tratadas com o tipo de dado correto. Sua função mais importante é servir como um tradutor seguro entre a API e o aplicativo: ele recebe os dados brutos e, através do método fromJson, converte tudo para um formato que o Flutter entende, prevenindo erros caso alguma informação venha incompleta.