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

### Preservar o estado do Fragment entre destruições e recriações do ciclo de vida

Existem situações em que se quer preservar os dados de um fragment, como por exemplo no uso de [**TabLayout**](https://github.com/ninalofrese/androidcore/wiki/TabLayout-e-ViewPager) e [**DialogFragment**](https://github.com/ninalofrese/androidcore/wiki/DialogFragment). Só que, os Fragments são chamados pelo construtor padrão (vazio), não por construtores específicos. Para resolver isso, é preciso criar um método que inicializará um novo fragmento com argumentos. O método guarda eles em um `Bundle` e passa o `Bundle` para o fragmento via `setArguments(Bundle)`. Desta forma, os dados do Fragment são armazenados pelo próprio sistema Android.

```
//NOVA INSTÂNCIA DA DialogFragment
public static DialogFragment newInstance(
            CreditCard cartao) {

    Bundle bundle = new Bundle();
    bundle.putParcelable(CARTAO_NOVO, cartao);

    DialogFragment dialog = new DialogFragment();
    dialog.setArguments(bundle);
    return dialog;
}

//CHAMADA
DialogFragment fragmento = DialogFragment.newInstance(argumento1, argumento2);
```

Assim, quando precisar criar um fragmento com argumentos, já tem o método pronto para ser usado e sem precisar de um objeto (por ser static). Quando precisar criar um fragmento vazio, o construtor da classe funciona, como de praxe.

```
DialogFragment fragmento = new DialogFragment();
```

Mais sobre isso: https://pt.stackoverflow.com/a/40815/164466

***

Comunicação:
- [Entre fragments](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-fragments)
- [De activity para fragment](https://github.com/ninalofrese/androidcore/wiki/Comunicação-activity-para-fragment)
- [De fragment para activity](https://github.com/ninalofrese/androidcore/wiki/Comunicação-fragment-para-activity)
- [Entre activities](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-activities)

