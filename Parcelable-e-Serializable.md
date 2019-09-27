
Não é possível passar objetos diretamente entre activities/ fragments. Para fazer isso o modelo dos objetos precisam implementar a interface de Parcelable ou Serializable.

**Mas porque não passar os campos diretamente com bundle?**

Se é só um campo, pode até compensar, mas se você tem de fato um objeto você não pode passar diretamente e, se tiver vários atributos, eles são passados avulsos com putInteger(), putDouble, etc. Aí o consumo de memória aumenta bastante, já que são passados de forma bruta. É para resolver também este problema que foi criado o Serializable, que transforma o objeto em binário, diminuindo o seu tamanho para passar com facilidade. Para melhorar ainda mais essa performance, criaram o Parcelable.

Sempre que precisa passar entre telas, se usa uma das práticas:

- **Serializable** pega um objeto que vai ser enviado para outra tela, deixa em binário e quando chega na outra tela ele deserializa.

- **Parcelable** faz a mesma coisa, deixa tudo em binário e facilita o envio de uma tela para outra. É sempre utilizado, principalmente para o caso de precisar usar o savedInstanceState com listas, onde requer que o objeto seja um Parcelable. Tem uma implementação mais complexa.

O link abaixo tem um exemplo de implementação em uma classe, e até em ArrayList.
https://medium.com/@lucas_marciano/por-que-usar-o-parcelable-ao-invés-do-serializable-5f7543a9c7f3