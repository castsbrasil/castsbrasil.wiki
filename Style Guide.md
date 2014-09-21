O RubyCasts Brasil segue o style guide definido [nesse repositório](https://github.com/bbatsov/ruby-style-guide) com algumas pequenas modificações que podem ser encontradas nesse [arquivo](https://github.com/RubyCastsBrasil/RubyCastsBrasil/blob/master/.hound.yml):

* A quantidade máxima de colunas para uma linha é de `125` ao invés do padrão que é `80`
* Comentários inline não são aceitos. Use o [yard](https://github.com/lsegal/yard) para documentação
* Evite fazer chamada de métodos em blocos como no exemplo:
```ruby
@collection.each do |item|
  item.update(value: 0)
end.fancy_method
```
* Nenhum estilo é utilizado em relação a strings (single quote x double quotes)
* Usar `%i` para definir array de símbolos
```ruby
before_action :whatever, only: %i(new create edit update)
```