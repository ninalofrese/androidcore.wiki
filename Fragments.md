É um pedaço da tela que pode ser reutilizado em outras partes do seu app. Ele faz parte de uma activity e depende dela para existir.

Um exemplo é o app do Gmail no tablet, que tem 3 fragmentos: menu à esquerda, lista de e-mails e corpo do e-mail. No celular, cada um deles é uma tela, mas só uma activity com vários fragmentos.
Outro exemplo é o bottom navigation do celular.

Vantagens:
- reutilização de telas (e é por esse motivo que elas não se comunicam diretamente, usam a Activity)
- diminui a duplicação de código
- permite modular uma activity
- facilita designs dinâmicos e acessíveis

### Ciclo de vida

![Ciclo de vida](Fragments/fragments/androidlifecycles.png)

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
transaction.replace(R.id.local_do_fragment, new MeuFragment()); //
transaction.commit();
```

### Comunicação entre fragmentos

A interface é uma ponte de comunicação. Implementa interface na activity e adiciona a um atributo.

1. Cria interface de comunicação (que é uma ponte de comunicação) só com a assinatura de um método contendo o parâmetro com o tipo de dado que vai ser passado por ele. **[Interface]**

```
public interface Comunicador{
void recebeMensagem(TipoDeDado tipodedado);
}
```

2. Implementa a interface na activity, importando a sobrescrita do método. Adicione a lógica depois. **[Activity]**

```
public class MainActivity implements Comunicador{

@override
public void recebeMensagem(TipoDeDado tipodedado){
  //Entra a lógica de receber a mensagem, diretamente ou por meio de método
}
}
```

3. A comunicação será iniciada no Fragment1, e para isso ela precisará de um objeto que fará essa comunicação, mas ela não pode usar diretamente o objeto da Activity, porque dificultaria se ela fosse chamada por outra activity. Por isso, é preciso criar um atributo (dependência) do tipo da interface, que é mais genérico e flexível. `private Comunicador comunicador;` **[Fragment1]**

4. Para garantir que a activity implemente a interface quando o Fragment1 é anexado, sobrescreva o método onAttach(). Ele atribui à variável o contexto em que está sendo executado na activity, mudando o tipo de dado para o genérico da interface, o que só deve acontecer se ele tiver sido implementado pelo contexto (activity). **[Fragment1]**

```
@Override //extendido pela classe Fragment
    public void onAttach(@NonNull Context context) {
        super.onAttach(context);
        
        //pode colocar ele dentro de um try/catch para não crashar na cara do usuário
        try {
            comunicador = (Comunicador) context;
        } catch (Exception e) {
            e.printStackTrace();
        }
        
        //Checa se o contexto da aplicação tem uma instância do comunicador
        if (context instanceof Comunicador){
          comunicador = (Comunicador) context;
        } else{
          throw new ClassCastException(context.toString() +
                    "must implement interface");
        }
    }
```

5. Agora a gente prepara o comunicador para enviar a mensagem do Fragment1 para a Activity, ao clicar no botão (ou botões), assim que a view for criada. **[Fragment1]**

```
public View onCreateView(LayoutInflater inflater, final ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        View view = inflater.inflate(R.layout.fragment_primeiro, container, false);

//Chamada do método que inicializa as views
        initViews(view);

        //Ação de clique no botão referente ao Android
        btnAndroid.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                //Criando um objeto
                TipoDeDado android = new SistemaOperacional(R.drawable.cupcake,
                        "Android Cupcake 1.5 lançado em 2000");
                
                //Também pode checar se o comunicador está nulo
                if(comunicador != null){
                  comunicador.recebeMensagem(TipoDeDado tipodedado);
                }
                
                //passagem do parametro do objeto android
                comunicador.recebeMensagem(android);
            }
        });

       //Retorno da view
        return view;

```

6. Faz o replace dos fragmentos (criando um método para colocar a transação que envolve essa troca) **[Activity]**

```
MainActivity

onCreate(){
  //Aqui está sendo chamado dentro do onCreate porque inicia com o primeiroFragment visível
  replaceFragment(R.id.container2, new PrimeiroFragment());
}

private void replaceFragment(int container, Fragment fragment){
        FragmentManager manager = getSupportFragmentManager();
        FragmentTransaction transaction = manager.beginTransaction();
        transaction.replace(container, fragment);
        transaction.commit();
    }
```

7. Agrupa os dados que serão enviados para o Fragment2. Pode ser colocado diretamente no método sobrescrito da interface `getMessage()` do **passo 2** ou em um método específico. **[Activity]**

```
public void setBundleToFragment(SistemaOperacional so, String CHAVE) {
//Instanciação do bundle
Bundle bundle = new Bundle();

//Setando um parcelable para o bundle através de chave e valor(valor objeto)
bundle.putParcelable(CHAVE, tipodedado);

//Instanciação do segundo fragmento
Fragment segundoFragment = new SegundoFragment();

//setando os valores do bundle para ser enviado para o segundo fragmento através do método setArguments()
segundoFragment.setArguments(bundle);

//Chamada do método que recarrega um fragmento em um container
replaceFragment(R.id.container1, segundoFragment);
}
```

8. O fragment2 só precisa receber os dados e mostrar. **[Fragment2]**

```
@Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        View view = inflater.inflate(R.layout.fragment_segundo, container, false);

        initViews(view);

        if(!getArguments().isEmpty()){
            SistemaOperacional sistemaOperacional = getArguments().getParcelable(SO_KEY);

            if(sistemaOperacional != null){

                Drawable drawable = getResources().getDrawable(sistemaOperacional.getImagem());

                imagem.setImageDrawable(drawable);
                txtNome.setText(sistemaOperacional.getNome());
            }
        }

        // Inflate the layout for this fragment
        return view;
    }
```

Links úteis:

- https://mobiledevhub.com/2017/12/11/android-fragments-fragment-fragment-communication/
- https://google-developer-training.github.io/android-developer-advanced-course-concepts/unit-1-expand-the-user-experience/lesson-1-fragments/1-2-c-fragment-lifecycle-and-communications/1-2-c-fragment-lifecycle-and-communications.html