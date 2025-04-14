# Desenvolvimento do Aplicativo – Filmes de Terror

Desenvolvemos um aplicativo básico no Flutter com o tema "Filmes de Terror", que exibe uma lista de filmes contendo informações como nome, descrição e data de lançamento. Para alimentar a interface com essas informações, utilizamos um arquivo JSON local chamado movie_descriptions.json.
No desenvolvimento, salvamos esse arquivo dentro da pasta assets do projeto e referenciamos corretamente no arquivo pubspec.yaml. 

Em seguida, utilizamos a função rootBundle.loadString() para carregar o conteúdo do JSON como uma string. Após isso, convertemos a string para uma estrutura de dados manipulável utilizando json.decode() da biblioteca dart:convert.
Esses dados foram armazenados em uma lista (movies), e a interface foi construída utilizando um ListView.builder, que utiliza essa lista e exibe cada item em um Card, contendo o título, a descrição e o ano de lançamento do filme. 

A exibição foi feita por meio de ListTile, garantindo uma visualização clara e organizada.
Todo o processo de carregamento dos dados foi feito dentro de um StatefulWidget, para que, ao concluir a leitura do JSON, a interface fosse atualizada automaticamente com os dados. Isso foi feito dentro do método initState(), chamando a função loadMovies() de forma assíncrona.