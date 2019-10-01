É um pedaço da tela que pode ser reutilizado em outras partes do seu app. Ele faz parte de uma activity e depende dela para existir.

Um exemplo é o app do Gmail no tablet, que tem 3 fragmentos: menu à esquerda, lista de e-mails e corpo do e-mail. No celular, cada um deles é uma tela, mas só uma activity com vários fragmentos.
Outro exemplo é o bottom navigation do celular.

Vantagens:
- reutilização de telas (e é por esse motivo que elas não se comunicam diretamente, usam a Activity)
- diminui a duplicação de código
- permite modular uma activity
- facilita designs dinâmicos e acessíveis

### Ciclo de vida

![Ciclo de vida](https://github.com/ninalofrese/androidcore/blob/master/Fragments/fragments/androidlifecycles.png)

**Diferenças**

| Activity  | Fragment |
| ------------- | ------------- |
| só roda uma por vez  | pode ter vários rodando ao mesmo tempo  |
| funciona por si só  | precisa de uma activity para ser apresentado  |
| código único  | pode ser reutilizado por outras activities  |

Um pouco mais sobre o uso de cada uma: https://guides.codepath.com/android/creating-and-using-fragments

### Instanciando um fragment dentro de uma activity

Para colocar um fragmento de tela dentro de uma activity precisamos iniciar uma transação, fazer o replace e commitar. Tudo isso dentro da classe FragmentManager.

```
FragmentManager manager = getSupportFragmentManager();
FragmentTransaction transaction = manager.beginTransaction();
//id do container (frameLayout, constraint, etc) - e instancia a tela do fragment nomeDaClasse()
transaction.replace(R.id.local_do_fragment, new MeuFragment());
transaction.commit();
```

### Adicionar fragmentos ao BackStack (navegação)

![Fragments BackStack](https://github.com/ninalofrese/androidcore/blob/master/Fragments/fragmentbackstack.png)

O **BackStack** é uma pilha que armazena estados da tela quando se navega entre fragments. O BackStack permite que os fragmentos também seja navegáveis quando se usa os padrões de navegação, como, por exemplo, voltar para a tela anterior. Em casos em que a navegação é toda por fragments (como em bottom navigations), é interessante adicionar as instâncias dos fragmentos ao BackStack.

```
transaction.addToBackStack(null);
transaction.commit(); //adicionar ao BackStack antes do commit
```

Caso queira ter um botão de voltar de um fragmento para outro, adicione no click do botão:

```
getSupportFragmentManager().popBackStack();
```

[Veja uma explicação detalhada do BackStack.](https://pt.stackoverflow.com/questions/17152/o-que-faz-popbackstack)

***

Comunicação:
- [Entre fragments](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-fragments)
- [De activity para fragment](https://github.com/ninalofrese/androidcore/wiki/Comunicação-activity-para-fragment)
- [De fragment para activity](https://github.com/ninalofrese/androidcore/wiki/Comunicação-fragment-para-activity)
- [Entre activities](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-activities)

