## Alguns conceitos

- **XML:** É a linguagem de marcação para estruturar as informações. Ao invés do HTML, usa-se o XML.
- **Views:** View é qualquer elemento dentro do espaço da tela. Elas podem ser ViewGroup, Button, TextView, ImageView, etc.

## Algumas comunicações do Java com a tela

- **Toast:** Mensagem que pode ser curta ou lenta, o posicionamento pode ser diferente do padrão (área inferior da tela)
- **SnackBar:** Mensagem que aparece em uma barra, pode ser curta ou lenta, o posicionamento não pode ser alterado. Interage melhor com [CoordinatorLayout](https://medium.com/@rusinikita/simple-view-dodging-with-coordinatorlayout-f13cc32e0de6).

```java
Toast.makeText(getApplicationContext(), "Não há dados!", Toast.LENGTH_SHORT).show();

Snackbar.make(viewCampos, "Mensagem", Snackbar.LENGTH_LONG).show();

//Centraliza posicionamento do Toast
Toast toast = Toast.makeText(this, texto, Toast.LENGTH_LONG);
toast.setGravity(Gravity.CENTER_HORIZONTAL | Gravity.CENTER_VERTICAL, 0, 0);
toast.show();
```

### Splash screen

É bem comum colocar timer na tela de splash.

```java
private ImageView imgSplash;
    private Timer timer = new Timer();

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_splash);

        imgSplash = findViewById(R.id.image_spash_background);

        imgSplash.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View view) {
                jump();
            }
        });

        timer.schedule(new TimerTask() {
            @Override
            public void run() {
                jump();
            }
        }, 3000);
    }

    private void jump() {
        timer.cancel();
        startActivity(new Intent(SplashActivity.this, RegisterActivity.class));
        finish();
    }
```

## Ajustes de tela

#### ScrollView

Permite que a tela seja "rolável". Encapsula todo o layout, incluindo o viewgroup da activity.

#### adjustResize

É utilizado quando componentes da interface serão cobertos pelo soft keyboard. Um exemplo: com um formulário, o botão de submit pode ser ocultado pelo teclado quando se insere algo no input.

Precisa ser adicionado em dois lugares, no `<activity>` dentro do arquivo manifest.xml, e no ViewGroup do layout.

```xml
//viewgroup (Constraint, Linear)
android:fitsSystemWindows="true"

//<activity> no manifest.xml
android:windowSoftInputMode="adjustResize"
```

#### CoordinatorLayout

É um layout que permite controlar melhor os filhos, tanto nos cliques como nas animações. As views podem ter `layout_anchor` e `layout_anchorGravity`, que podem ser utilizados para colocar alguma view flutuando relativamente à outra.

https://android.jlelse.eu/coordinatorlayout-basic-8040c74cf426

https://medium.com/android-dev-br/design-support-library-c2c7aebd8cb

#### Visibilidade

É possível manipular a visibilidade das views nas telas para que apareçam/ desapareçam conforme desejado. É importante lembrar que `setVisibility(View.GONE)` "esconde" também o espaço que a view ocupa na tela, enquanto `setVisibility(View.INVISIBLE)` reserva o espaço que a view ocuparia. 

## Material Design

Ces Michelin - https://twitter.com/cesmichelin

https://material.io/
http://brandcolors.net/

- Menu hambuguer fica em uma área onde o dedo é mais difícil de alcançar. Por isso, as informações menos relevantes ficam dentro dela. Por isso, o menu embaixo é mais fácil de acessar.