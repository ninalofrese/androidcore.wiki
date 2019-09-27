Como exemplo, montei um projeto com a seguinte estrutura:

- Activity 1 - contém os campos para input e botão de enviar
- Activity 2 - activity que abriga o fragment
- Fragment - contém um textView que terá a informação passada da activity 1.

1. Passei os dados conforme a Comunicação para Activity. [Activity 1]

```
btnEnviar.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                nome = inputNome.getEditText().getText().toString();

                if (!nome.isEmpty()) {
                    Intent intent = new Intent(InputActivity.this, MainActivity.class);

                    Bundle bundle = new Bundle();

                    bundle.putString(NOME_KEY, nome);

                    intent.putExtras(bundle);

                    startActivity(intent);
                } else {
                    inputNome.setError("Preencha o nome");
                }
            }
        });
```

2. Primeiro, a activity 2 vai receber os dados da 1 normalmente, pegando os dados do bundle. O que passará os dados para o fragment é setar argumentos para ele antes que seja colocado no replace da transação. [Activity 2]

```
public static final String MSG_KEY = "name" ;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Intent intent = getIntent();

        if (intent != null && intent.getExtras() != null) {
            Bundle bundle = intent.getExtras();

            String nome = bundle.getString(NOME_KEY);


            replaceFragment(R.id.container, new ShowFragment(), nome);
        }
    }

    public void replaceFragment(int container, Fragment fragment, String nome) {
        FragmentManager manager = getSupportFragmentManager();
        FragmentTransaction transaction = manager.beginTransaction();
        Bundle bundle = new Bundle();
        bundle.putString(MSG_KEY, nome);
        fragment.setArguments(bundle);
        transaction.replace(container, fragment);
        transaction.commit();
    }
```

3. Para exibir os dados no Fragment, precisa pegar os argumentos e colocar no textview. [Fragment]

```
@Override
    public View onCreateView(LayoutInflater inflater, ViewGroup container,
                             Bundle savedInstanceState) {
        // Inflate the layout for this fragment
        View view = inflater.inflate(R.layout.fragment_show, container, false);

        displayNome = view.findViewById(R.id.display_nome);

        if(!getArguments().isEmpty()){
            String nome = getArguments().getString(MSG_KEY);
            displayNome.setText(nome);
        }

        return view;
    }
```

O projeto também mostra o caminho inverso. O código dele está aqui, e as orientações para comunicar de fragment para activity está aqui.