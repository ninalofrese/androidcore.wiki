![Diagrama de comunicação entre activities](https://github.com/ninalofrese/androidcore/blob/master/ComponentsActivities/comunicacaoentreactivities/comunicacaoactivities-2.jpg)

**Activity 1 - Origem**
1. Primeiro registre a intenção de enviar dados para uma outra activity, instanciando uma **Intent** e informando qual a origem e qual o destino.
2. Cria um "pacote" que será usado para **agrupar** os valores, ou seja, instancia um Bundle.
3. Coloca os valores no "pacote", um por um, usando uma chave como referência. `putString(chave, valor);`
4. Coloca o pacote na intenção `intent.putExtras(bundle);`
5. Começa uma nova activity usando os dados da intenção `startActivity(intent)`

**Activity 2 - Destino**
1. Pega a intenção que foi enviada para ela. `Intent intent = getIntent();`
2. Pega o pacote que foi enviado dentro do intent `Bundle bundle = intent.getExtras();`
3. Pega os valores do pacote, um por um, buscando pela chave. `String nome = bundle.getString("NOME");`

Depois desse ponto, os valores podem ser manipulados e/ou exibidos, usando `textview.setText(nome)`, por exemplo.