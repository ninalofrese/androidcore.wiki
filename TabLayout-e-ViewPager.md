## TabLayout

É recomendado pelo Material Design que se tenha só até 3 tabs

## ViewPager (só swipe)

Permite mudar de fragment pelo gesto. Esse tipo de navegação por tabs também é usada em carrossel.

- Lista horizontal com fragmentos
- Funcionamento é similar ao Recycler
- Precisa de um adapter (de fragments)

Estrutura:

- XML: Uma activity principal com um ViewPager (o container dos fragmentos das tabs) e o TabLayout (onde entra os títulos das tabs). Pode ser dentro da AppBarLayout ou em outros pontos da página.

- Uma classe modelo com os atributos normais e um atributo do tipo Fragment. Também com construtores, getters e setters.

- Um novo fragmento (java e layout) com o que será o conteúdo das tabs. No Java, ele terá um método estático que poderá criar uma nova instância sendo chamado fora do fragmento. No entanto, tanto a origem e o destino da comunicação são intermediados pelo fragmento.

```
//o static não precisa de instância para ser chamado, e o parâmetro pode ser os atributos ou um objeto
public static Fragment novaInstancia(int imagem, String nomeAlbum) {
    FotoFragment fotoFragment = new FotoFragment();
    Bundle bundle = new Bundle();

    //as chaves sao privadas, entao esse metodo vai ser usado aqui
    bundle.putInt(IMAGEM, imagem);
    bundle.putString(NOME, nomeAlbum);

    fotoFragment.setArguments(bundle);

    return fotoFragment;
}
```

```
//Dentro do onCreateView

if (getArguments() != null) {

    int imagemRecebida = getArguments().getInt(IMAGEM);
    String nomeRecebido = getArguments().getString(NOME);

    Drawable drawable = getResources().getDrawable(imagemRecebida);

    txtNomeAlbum.setText(nomeRecebido);
    imgAlbum.setImageDrawable(drawable);
}
```

- MainActivity cria uma lista do tipo ArrayList e popula ela criando uma nova instância do modelo, passando os dados, e quando chega na hora de passar o Fragment requerido no construtor, passa o Fragment.novaInstancia. Depois, cria uma instância do adapter passando a lista e adiciona ao ViewPager

```
//no OnCreate()
List<Album> listaAlbum = new ArrayList<>();

listaAlbum.add(new Album("The Source",
    FotoFragment.novaInstancia(R.drawable.thesource, "The Source")));
listaAlbum.add(new Album("Into the Electric Castle",
    FotoFragment.novaInstancia(R.drawable.intotheelectric, "Into the Electric Castle")));
listaAlbum.add(new Album("The Theory of Everything",
    FotoFragment.novaInstancia(R.drawable.thetheoryofeverything, "The Theory of Everything")));
        
AlbumAdapter adapter = new AlbumAdapter(getSupportFragmentManager(), listaAlbum);

ViewPager viewPager = findViewById(R.id.viewPager);
viewPager.setAdapter(adapter);

TabLayout tabLayout = findViewById(R.id.tabs);

viewPager.setOffscreenPageLimit(listaAlbum.size());

tabLayout.setupWithViewPager(viewPager);
```

***

Links:

- http://www.androidhive.info/2015/09/android-material-design-working-with-tabs/