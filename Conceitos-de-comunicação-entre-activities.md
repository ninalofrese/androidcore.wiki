## Comunicação entre activities

Cada activity é uma instância diferente, então para uma ter acesso a dados da outra se transporta por meio de Intents.

#### Intent

```
// usada quando só quer iniciar uma nova activity, sem passar dados, com uma intenção vazia
startActivity(new Intent(this, mainActivity.class));

//essa construção permite passar algum dado
Intent intent = new Intent(this, DestinoActivity.class);
startActivity(intent);
```

#### Bundle
É como se fosse um container que vai **agrupar** os dados para colocar no Intent e mandar para uma outra activity. Ele é do tipo Map, como uma coleção.

- Bundle é um map que só trabalha com chaves do tipo String.

**Activity de origem**

```
Intent intent = new Intent(this, DestinoAcitivity.class);
String nome = edittext.getText().toString();
int idade = (int) edittext.getText().toString();

Bundle bundle = new Bundle();
bundle.putString("NOME", nome); //poderia ser putBoolean, putInteger, etc.
bundle.putInt("IDADE", idade);
intent.putExtras(bundle); //passa a bundle para o intent

startActivity(intent);
```

**Activity de destino**

```
Intent intent = getIntent();
Bundle bundle = intent.getExtras();
String nome = bundle.getString("NOME");
int idade = bundle.getInt("IDADE");

textNome.setText(nome);
```

#### Constantes

```
public static final String NOME_KEY = "nome";
public static final String TELEFONE_KEY = "telefone";
```

- Precisa ser visível para todo mundo (_public_) 
- Não precisa ter um objeto/instância para ser chamada (_static_)
- Não pode mudar, imutável (_final_)

ENUM é uma lista que guarda uma lista de constantes.

***

Comunicação:
- [Entre fragments](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-fragments)
- [De activity para fragment](https://github.com/ninalofrese/androidcore/wiki/Comunicação-activity-para-fragment)
- [De fragment para activity](https://github.com/ninalofrese/androidcore/wiki/Comunicação-fragment-para-activity)
- [Entre activities](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-activities)

