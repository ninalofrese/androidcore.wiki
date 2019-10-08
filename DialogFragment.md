# Dialog

O dialog, também conhecido como modal ou popup, é uma view que sobrepõe outras views para pedir atenção ou ação do usuário. Por padrão (com o onCreateDialog()) é utilizado com no máximo 3 opções (uma positiva, uma negativa e uma neutra), mas possui infinitas possibilidades, como carregar RecyclerViews, Checklists, Datepicker, etc.

[Link da documentação](https://developer.android.com/guide/topics/ui/dialogs?hl=pt-br#java)

## Diferenças entre Dialog API/ AlertDialog API e API DialogFragment

Até a versão 2.3 do Android, a forma de exibir modals para os usuários era por meio do AlertDialog. Ele é simples de construir, mas pode gerar problemas por não ser flexível com os ciclos de vida da activity ou do fragment que contém ele. Por exemplo, ele pode dar o erro "Dialog has leaked" porque, ao virar a tela, ele não muda dinamicamente. 

```
//ALERTDIALOG
int x = 0;

//Cria o dialog
@Override
protected Dialog onCreateDialog(int id) {
  AlertDialog dialog = new AlertDialog.Builder(this)
    .setTitle("Título")
    .setMessage("Deseja exibir "+ x++)
    .setPositiveButton("Sim", null) // Listener aqui
    .setNegativeButton("Não", null) // e aqui
    .create();
  return dialog;
}
//Altera o dialog
@Override
protected void onPrepareDialog(int id, Dialog dialog) {
  ((AlertDialog)dialog).setMessage("Mensagem "+ x++);
  super.onPrepareDialog(id, dialog);
}
 
public void abrirAlert(View v){
  showDialog(0);
}
```

Por conta dessa inflexibilidade, criou-se o DialogFragment, que se comporta basicamente como um fragment e garante o processo correto durante os eventos do ciclo de vida de uma activity. Ele tem uma implementação um pouco mais complexa se comparado ao AlertDialog, mas compensa pois o Android gerencia os eventos sozinhos, além de trabalhar com elementos mais dinâmicos.

## Passos para criar um DialogFragment

1. Crie um novo Fragment (Blank) e substitua o extends de Fragment por DialogFragment

> Utilize **android.support.v4.app.DialogFragment** ou **androidx.fragment.app.DialogFragment** (novas versões), ao invés de android.app.DialogFragment (depreciada)

2. Pense em como vai criar o seu layout. Você pode criar diretamente no Java com o `onCreateDialog()`, recomendado no caso de textos e ações simples, ou pode criar o seu layout no xml e montar a lógica no `onCreateView()`. Neste caso, você pode montar seu layout no fragment criado pela IDE no passo 1.

> Se você for utilizar o método `onCreateDialog()` ao invés do método `onCreateView()` para criar a sua caixa de diálogo, você não deve utilizar o método `setStyle()` da DialogFragment, e deve também comentar o `onCreateView()`, já que este tem preferência quando o DialogFragment invoca.

3. Crie uma nova instância do seu [Fragment](https://github.com/ninalofrese/RecipesDH/blob/extras/app/src/main/java/com/example/recipes/views/DialogFragment.java) como static e passe o parâmetro que você vai "salvar". Você terá que criar uma nova chave para adicionar ao Parcelable. _(Note que aqui eu já tenho o meu modelo CreditCard com Parcelable implementado)_

```
public static ModalFragment newInstance(
            CreditCard cartao) {

    Bundle bundle = new Bundle();
    bundle.putParcelable(CARTAO_NOVO, cartao);

    ModalFragment dialog = new ModalFragment();
    dialog.setArguments(bundle);
    return dialog;
}
```

4. Ele precisará comunicar os dados do dialog (fragment) para a activity (neste caso). Por isso, precisa ter uma interface que servirá de comunicadora (ou listener). Crie a interface e implemente na activity de destino, e crie uma variável do tipo da interface e adicione ao `onAttach()`.

```
@Override
public void onAttach(@NonNull Context context) {
    super.onAttach(context);

    if (context instanceof DialogBack) {
        listenerOK = (DialogBack) context;
    } else {
        throw new ClassCastException(context.toString() +
                "must implement interface");
    }
}
```

> Assim, você pode chamar o método da interface no botão `listenerOK.onClickBack(cartaoCredito);`, passando os dados.

5. Eu optei por criar o dialog com um layout personalizado dentro de uma RelativeLayout, que [ficou assim](https://github.com/ninalofrese/RecipesDH/blob/extras/app/src/main/res/layout/fragment_dialog.xml). 

6. No [DialogFragment.java](https://github.com/ninalofrese/RecipesDH/blob/extras/app/src/main/java/com/example/recipes/views/DialogFragment.java), fiz todas as ações dos botões no onCreateView. Note que fiz uma condicional que verifica se tem argumentos sendo passados e, se tiver, o salvamento deles edita o objeto atual e, caso não tenha argumentos, ele cria um novo objeto. Fiz desta forma porque estou usando uma RecyclerView para listar os cartões e um FloatingActionButton para adicionar novos cartões, que serão instanciados de forma diferente, mas mostram o mesmo fragment. Portanto, minha interface tem 2 métodos, um para criar um novo item na lista e outro para alterar.

```
@Override
public View onCreateView(LayoutInflater inflater, ViewGroup container,
                         Bundle savedInstanceState) {
    // Inflate the layout for this fragment
    View view = inflater.inflate(R.layout.fragment_dialog, container, false);
    initViews(view);

    if (getArguments() != null) {
        cartaoCredito = getArguments().getParcelable(CARTAO_NOVO);

        cardName.getEditText().setText(cartaoCredito.getName());
        cardNumber.getEditText().setText(String.format(Locale.US, "%d", cartaoCredito.getNumber()));
        cardCode.getEditText().setText(String.format(Locale.US, "%d", cartaoCredito.getSafeCode()));

        buttonOK.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                String nome = cardName.getEditText().getText().toString();
                String number = cardNumber.getEditText().getText().toString();
                String code = cardCode.getEditText().getText().toString();

                cartaoCredito.setName(nome);
                cartaoCredito.setNumber(Long.parseLong(number));
                cartaoCredito.setSafeCode(Integer.parseInt(code));

                if (listenerOK != null) {
                    listenerOK.onClickBack(cartaoCredito);
                    dismiss();
                }
            }
        });
    } else {
        buttonOK.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                String nome = cardName.getEditText().getText().toString();
                String number = cardNumber.getEditText().getText().toString();
                String code = cardCode.getEditText().getText().toString();

                CreditCard novoCartao = new CreditCard(nome, Long.parseLong(number), Integer.parseInt(code));

                if (listenerOK != null) {
                    listenerOK.onNewItem(novoCartao);
                    dismiss();
                }

            }
        });
    }

    buttonCancel.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            dismiss();
        }
    });

    return view;
}
```

7. No meu caso, minha [Activity](https://github.com/ninalofrese/RecipesDH/blob/extras/app/src/main/java/com/example/recipes/views/CreditCardActivity.java) tem um RecyclerView e um FloatingActionButton. Isso a torna a origem dos dados (ao clique do CardView) e também a de destino (quando itens são editados ou criados). Apesar disso, parte da implementação é como a de uma RecyclerView com Listener. Abaixo segue as coisas diferentes que fiz:

```
//Ação do FloatingActionButton, dentro do OnCreate()
FloatingActionButton fab = findViewById(R.id.add_credit_card);
    fab.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            FragmentManager manager = getSupportFragmentManager();
            DialogFragment novoCartao = new DialogFragment();
            novoCartao.show(manager, "fragment_dialog");
        }
    });

//Clique no CardView que abre o dialog, passando os dados
@Override
public void onCardClick(CreditCard cartao) {
    FragmentManager manager = getSupportFragmentManager();
    DialogFragment editNameDialogFragment = DialogFragment.newInstance(cartao);
    editNameDialogFragment.show(manager, "fragment_dialog");
}

//Clique no botao de OK do Dialog quando item é editado (via CardView)
@Override
public void onClickBack(CreditCard cartao) {
    adapter.updateItem(listaCartao.indexOf(cartao), cartao);
}

//Clique no botão de OK do Dialog quando item é criado (via FloatingActionButton)
@Override
public void onNewItem(CreditCard cartao) {
    adapter.insertItem(cartao);
}
```

8. Ok, Agora essa parte é muito mais RecyclerView do que Dialog. As ações que modificam itens da lista precisam ser gerenciadas pelo [adapter](https://github.com/ninalofrese/RecipesDH/blob/extras/app/src/main/java/com/example/recipes/adapters/CreditCardsAdapter.java). É o método `onBindViewHolder()` que lida com os métodos "notify", apesar dos métodos abaixo não serem criados dentro dele, é ele que vai ser responsável por mudar a visualização dos itens.

```
//Atualiza os dados de um item da lista
public void updateItem(int position, CreditCard novoCartao) {
    CreditCard velhoCartao = creditCardList.get(position);
    velhoCartao.setName(novoCartao.getName());
    velhoCartao.setNumber(novoCartao.getNumber());
    velhoCartao.setSafeCode(novoCartao.getSafeCode());
    notifyItemChanged(position, velhoCartao);
}

//Adiciona um novo item à lista e notifica o adapter. 
public void insertItem(CreditCard cartao) {
    creditCardList.add(cartao);
    notifyItemInserted(getItemCount());
}
```

***

Links úteis:
- [Código do projeto em que usei DialogFragment - Recipes DH](https://github.com/ninalofrese/RecipesDH/tree/extras/app/src/main)
- https://medium.com/@android2ee/dialogfragment-coding-rules-93837b9c918
- https://medium.com/@nglauber/adeus-alertdialog-bem-vindo-dialogfragment-dfaa887b575d
- [Listas com RecyclerView - Adicionar, editar ou remover itens da lista](https://medium.com/android-dev-br/listas-com-recyclerview-d3f41e0d653c)
