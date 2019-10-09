
Não é possível passar objetos diretamente entre activities/ fragments. Para fazer isso o modelo dos objetos precisam implementar a interface de Parcelable ou Serializable.

**Mas porque não passar os campos diretamente com bundle?**

Se é só um campo, pode até compensar, mas se você tem de fato um objeto você não pode passar diretamente e, se tiver vários atributos, eles são passados avulsos com putInteger(), putDouble, etc. Aí o consumo de memória aumenta bastante, já que são passados de forma bruta. É para resolver também este problema que foi criado o Serializable, que transforma o objeto em binário, diminuindo o seu tamanho para passar com facilidade. Para melhorar ainda mais essa performance, criaram o Parcelable.

Sempre que precisa passar entre telas, se usa uma das práticas:

- **Serializable** pega um objeto que vai ser enviado para outra tela, deixa em binário e quando chega na outra tela ele deserializa.

- **Parcelable** faz a mesma coisa, deixa tudo em binário e facilita o envio de uma tela para outra. É sempre utilizado, principalmente para o caso de precisar usar o savedInstanceState com listas, onde requer que o objeto seja um Parcelable. Tem uma implementação mais complexa.

O link abaixo tem um exemplo de implementação em uma classe, e até em ArrayList.
https://medium.com/@lucas_marciano/por-que-usar-o-parcelable-ao-invés-do-serializable-5f7543a9c7f3

## Trabalhando com Lists

É preciso ter cuidado ao ter uma lista dentro de uma classe modelo que implementa Parcelable. Quando se usa `List<Tipo>` ou `ArrayList<Tipo>` ele pode não entender direito como manipular este dado. Em algumas versões do Android Studio, ele reconhece um TypedArrayList na hora de ler os dados do Parcel, e um List na hora de gravar. Essa inconsistência gera erros.

De acordo com a documentação, uma List normal (sem tipo especificado), é tratada pelo `writeList(List val)` ou o `readList (List outVal, ClassLoader loader)`

[Documentação do writeList()](https://developer.android.com/reference/android/os/Parcel.html#writeList(java.util.List))

[Problema similar de construção do Parcelable com ArrayList](https://medium.com/@ma.labbao/do-not-forget-to-implement-parcelable-on-object-fields-inside-your-parcelable-object-24ff0a2c9de9)

[Diferenças entre readTypedList() e createTypedList()](https://stackoverflow.com/a/52713212/12143117)

> Há alguns métodos que oferecem um jeito mais eficiente de trabalhar com Parcelables: `writeTypedObject(T, int)`, `writeTypedArray(T[], int)`, `writeTypedList(List)`, `readTypedObject(Parcelable.Creator)`, `createTypedArray(Parcelable.Creator)` e `createTypedArrayList(Parcelable.Creator)`. Estes métodos não gravam a informação de classe do objeto original: em vez disso, o responsável por chamar a função de leitura deve saber que tipo esperar e passar no Parcelable.Creator apropriado para construir um novo objeto e ler seus dados.

[writeList vs. writeTypedList](http://kaiwuli.blogspot.com/2017/05/writelist-vs-writetypedlist-for.html)