Como exemplo, montei um projeto com a seguinte estrutura:
- Activity 1 - activity que abriga o fragment
- Fragment - contém um campo e um botão
- Activity 2 - activity que contém um textView e terá a informação passada do fragment que está na outra activity
- Interface comunicador - será a ponte de comunicação entre a Activity 1 e o fragment

1. Cria a interface e a assinatura do método. Ela será a ponte que fará a comunicação do fragment com a activity 1, para onde os dados vão antes de ir para a Activity 2. **[Interface]**

```
public interface Comunicador {
    void deliverMessage(String mensagem);
}
```

2. A interface precisa primeiro ser aplicada em 2 lugares: **implementada na Activity 1, onde o método sobrescrito terá a lógica para fazer a comunicação (a lógica pode ser inserida depois, como no passo 5)** e, depois, na verificação do `onAttach()`, que vai conferir se o comunicador está dentro do contexto da activity do fragmento. **[Fragment]**

```
@Override
    public void onAttach(@NonNull Context context) {
        super.onAttach(context);

        if(context instanceof Comunicador){
            comunicador = (Comunicador) context;
        } else{
            throw new ClassCastException(context.toString() +
                    " must have interface implemented");
        }
    }
```

3. Agora é só colocar a informação no comunicador e chamar o método. Quando clicar no botão, ele vai passar o nome pelo método, usando a implementação lógica que vai ser feita na activity, no passo 5.

```
initViews(view);

        btnEnviar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                String nome = inputNome.getEditText().getText().toString();

                comunicador.deliverMessage(nome);
            }
        });
```

4. Precisa fazer a substituição do container pelo fragmento na Activity 1. **[Activity 1]**

```
@Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_input_f);
        //chama o replace assim que abre a tela
        replaceFragment(R.id.container_input_fragment, new InputFragment());
    }

    public void replaceFragment(int container, Fragment fragment){
        FragmentManager manager = getSupportFragmentManager();
        FragmentTransaction transaction = manager.beginTransaction();
        transaction.replace(container, fragment);
        transaction.commit();
    }
```

5. Quando o comunicador for entregar a mensagem, quero que ele leve da minha Activity 1 para a 2 para exibição. É basicamente a comunicação entre activities normal, mas usando o método sobrescrito da interface `deliverMessage` pra isso. **[Activity 1]**

```
@Override
    public void deliverMessage(String mensagem) {
        Intent intent = new Intent(InputFActivity.this, FinalActivity.class);
        Bundle bundle = new Bundle();

        bundle.putString(NOME_FRAG_KEY, mensagem);
        intent.putExtras(bundle);

        startActivity(intent);
    }
```

6. A activity 2 receberá da activity 1 normalmente. **[Activity 2]**

```
displayNome = findViewById(R.id.display_frag_nome);

        Intent intent = getIntent();

        if(intent != null && intent.getExtras() != null){
            Bundle bundle = intent.getExtras();

            String nome = bundle.getString(NOME_FRAG_KEY);

            displayNome.setText(nome);
        }
```