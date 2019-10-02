## Conceitos

### Drawer Layout
É o container superior para o conteúdo da "gaveta", que pode ser aberta do lado direito (START), esquerdo (END) ou de ambos os lados. 

### Navigation Drawer
É o menu de navegação que vai dentro do DrawerLayout.

### Action Bar
É a barra superior que concentra as ações de páginas do Android. É comum ter o menu hambuguer(Drawer) ou o menu de três pontos, além de botão Voltar, Editar, Compartilhar, etc.

### Menu Item
É o menu que fica nos três pontinhos da Action Bar.

## Configuração de componentes

Depois de fazer a limpeza dos arquivos gerados pela versão mais nova do Android Studio.

### HomeActivity (activity criada com o DrawerNavigation)

1. Configurar inicialmente o comunicador, implementando a interface Comunicador e sobrescrever seu método (não precisa de lógica neste momento).

2. O `ActionBarDrawerToggle` configura o ícone de menu que abre e fecha o Navigation Drawer. Ao instanciar ele no onCreate(), oferecemos um contexto pai (que é a própria activity ou a activity do fragmento), uma instância do DrawerLayout para vincular a ActionBar, uma instância da Toolbar para vincular o DrawerLayout a si mesmo e as strings de abertura e fechamento, para acessibilidade. Depois, é preciso setar para que o Drawer abra essa instância do toggle e, depois, sincronizar o estado (aberto/fechado) de acordo com essa toggle.

```
ActionBarDrawerToggle toggle = new ActionBarDrawerToggle(
   this, drawer, toolbar, R.string.navigation_drawer_open, R.string.navigation_drawer_close
);

drawer.addDrawerListener(toggle);
toggle.syncState();
```

3. Depois, precisa configurar o que acontece com os itens do menu. Você pega o objeto já criado pelo Android Studio e insere o método responsável por essa configuração `setNavigationItemSelectedListener`. Dentro dele, você vai manipular os itens do menu pelo id deles, verificando cada um dos itens setado no xml `menu/activity_nome_drawer.xml`. Cada item vai substituir a activity pelo fragmento correspondente e, deve fechar a gaveta.

```
navigationView.setNavigationItemSelectedListener(new NavigationView.OnNavigationItemSelectedListener() {
  @Override
  public boolean onNavigationItemSelected(@NonNull MenuItem menuItem) {
    int id = menuItem.getItemId();

    if (id == R.id.nav_music) {
      replaceFragment(new BandaFragment());
    } else if (id == R.id.nav_food) {
      replaceFragment(new ComidaFragment());
    }else if (id == R.id.nav_musics) {
      replaceFragment(new ListasMusicasFragment());
    }
    //fecha a gaveta para a esquerda (start)
    drawer.closeDrawer(GravityCompat.START);
      return true;
    }
});
```

4. Caso o usuário queira fechar com o botão ou gesto nativos do Android, o comportamento tem que mudar para fechar a gaveta, e não o aplicativo. Por isso, precisa sobrescrever o método `onBackPressed()` e implementar a lógica

```
@Override
public void onBackPressed() {
    if (drawer.isDrawerOpen(GravityCompat.START)) {
        drawer.closeDrawer(GravityCompat.START);
    } else {
        super.onBackPressed();
    }
}
```

5. Agora acontece a configuração do menu de três pontos. Da mesma forma que no passo 4, o método `onOptionsItemSelected` lista as ações dos itens do menu pelo id. Este método já vem sobrescrito na versão mais nova do Android, mas precisa adicionar a lógica.

```
@Override
public boolean onOptionsItemSelected(@NonNull MenuItem item) {
    int id = item.getItemId();

    if (id == R.id.action_sair) {
        startActivity(new Intent(HomeActivity.this, StartActivity.class));

        return true;
    }

    return super.onOptionsItemSelected(item);
}
```

6. Para trocar os fragmentos na HomeActivity, precisa desenvolver e implementar o replaceFragment que será usado por todos os itens de menu.

```
public void replaceFragment(Fragment fragment) {
    FragmentManager manager = getSupportFragmentManager();
    FragmentTransaction transaction = manager.beginTransaction();
    transaction.replace(R.id.container, fragment);
    transaction.commit();
}
```

7. Aplicar a lógica ao método sobrescrito do Comunicador.

```
@Override
public void receberMensagem(String mensagem) {
    Bundle bundle = new Bundle();
    bundle.putString(BANDA_KEY, mensagem);

    Fragment fotoFragment = new FotoBandaFragment();
    fotoFragment.setArguments(bundle);

    replaceFragment(fotoFragment);
}
```

Depois disso, prosseguir com a lógica da [comunicação entre os fragmentos](https://github.com/ninalofrese/androidcore/wiki/Comunicação-entre-fragments) que compõem o menu.

## Code Snippets

### Adicionar o botão de voltar em uma tela

```
//Adicionar no onCreate()

//Insere o botão no ActionBar
if (getSupportActionBar() != null) {
    getSupportActionBar().setDisplayHomeAsUpEnabled(true);
}

//fora do onCreate(), sobrescrever o método onSupportNavigateUp() para colocar a ação no botão
@Override
public boolean onSupportNavigateUp() {
    finish();
    return true;
}
```
