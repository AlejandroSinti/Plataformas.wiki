Aqui dejo el modelo conceptual de el proyecto de plataformas de streaming (https://app.genmymodel.com/api/projects/_YRrxcP9HEe2JlLbgf0QSMg/diagrams/_YRsYgv9HEe2JlLbgf0QSMg/svg)

# Glosario
## Plataformas:
La clase **plataforma** tiene como atributos nombre,logo,descripción,empresa y esta relacionada con otras 2 clases que son streamer y canales, con la clase streamer su asociación es de agregación ya que una plataforma tiene streamers pero estas dos pueden existir independientemente y es de 1 a muchos la otra clase canales esta relacionada con una asociación de composición ya que una plataforma no pude existir sin los canales y es de muchos.
## Canales:
La clase **canales** tiene los atributos de nombre,banner,nombrestreamer y descripción y se relaciona 2 clases una de ellas es plataformas y esta asociada por composición ya que no puede existir sin una plataforma ademas es de 1 a muchos la otra clase es Streamer que esta relacionada tambien por composición ya que un streamer hace parte y esta compuesto por un canal es de 1.
## Streamer: 
La clase **Streamer** se compone con los atributos de nickname,descripción y lista de redes y esta relacionada por 3 clases una de ellas es plataformas con la que se asocia por agregación ya que los ciclos de vida de los objetos son independientes uno del otro y es de 1 a muchos la otra clase es canales y se relaciona por composición ya que cada uno hace parte del otro ya que si se elimina uno de los dos dejan de existir y es de 1 la ultima clase con la que se relaciona es stream y también es por medio de composición por la misma razón que canales esta relacionada de 1 a 1.
## Stream:
La clase **stream** solo tiene como atributo nombre y se relaciona con 2 clases una de ellas streamer por medio de composición ya que una hace parte de la otra ademas de ser de 1 y la otra es categoría también por composición y su relación es de 1 a 1.
## Categoría:
Esta clase cuenta con los atributos de nombre, descripción he imagen y solo se relaciona con stream por medio de composición ya que un stream contiene de por si una categoría y no pueden estar separadas se relaciona de 1 a 1.
 

