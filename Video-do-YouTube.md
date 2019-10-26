No app SweetMusic, existia a necessidade de mostrar os vídeos de cada música enviada pela API. Como a API oferece os vídeos do youtube, pensei em colocá-lo em um dialog ativado por um botão no RecyclerView e permitir o Picture in Picture, para que o usuário pudesse fazer outras coisas no celular sem interromper a música.

O que segue abaixo é como eu apliquei ele para atender este projeto.

## A API

Primeiro, a versão da API para rodar o [Android Youtube Player](https://github.com/PierfrancescoSoffritti/android-youtube-player) precisa ser pelo menos a 17. Por isso, precisa mudar no `build.gradle` da application o `minSdkVersion` para 17.

No mesmo arquivo, implementar a API:

```
implementation 'com.pierfrancescosoffritti.androidyoutubeplayer:core:10.0.5'
```

## As Views

Primeiro, criei uma activity para abrigar o video player. A API tem uma implementação do nativo `YouTubePlayerView`.

```
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    xmlns:tools="http://schemas.android.com/tools"
    android:layout_width="match_parent"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:background="@null"
    tools:context=".VideoActivity">

    <com.pierfrancescosoffritti.androidyoutubeplayer.core.player.views.YouTubePlayerView
        android:id="@+id/youtube_player_view"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:background="@null"
        app:showFullScreenButton="false" />

</LinearLayout>
```

No meu caso, essa activity ficará sobreposta, ou seja, ela deverá funcionar como um dialog. Por isso, altero algumas coisas no `AndroidManifest.xml`.

```
 <activity
    android:name=".views.video.VideoActivity"
    android:configChanges="orientation|screenSize|keyboardHidden|smallestScreenSize|screenLayout"
    android:excludeFromRecents="true"
    android:hardwareAccelerated="true"
    android:resizeableActivity="true"
    android:supportsPictureInPicture="true"
    android:theme="@style/Theme.MaterialComponents.BottomSheetDialog" />
```

Eu tive 2 problemas decorrentes dessa implementação em Dialog. O primeiro é que no momento que ele redimensiona para o Picture in Picture dá uma distorcida, e o segundo é, usando esse theme acima, ele cria uma espécie de sombra no player no Picture in Picture. Mas caso você vá usar em uma Activity ou Fragment de temas normais, ela deve funcionar perfeitamente.

## A lógica

A implementação do Android YouTube Player é bem simples, a documentação oferece tudo que é necessário para players mais simples.

Se é apenas para fazer um player normal, sem a função de Picture in Picture, é necessário apenas algumas linhas de código. No exemplo, faço em um método à parte, que será chamado no `onCreate` da Activity.

Nele, além de inicializar a view do `YouTubePlayerView`, tem uma coisa que controla o comportamento da activity/ fragment quando o usuário para a aplicação. Como o `YouTubePlayerView` implementa a interface `LifecycleObserver`, é possível permitir que a activity reconheça o ciclo de vida atual e pausar o vídeo quando o usuário parar a aplicação. [Tem uma explicação sobre o LifecycleObserver aqui](https://github.com/PierfrancescoSoffritti/android-youtube-player#lifecycleobserver).

Além disso, se não pretende ter um Picture in Picture na aplicação, para rodar o vídeo em background, você pode apenas ignorar a chamada do `initPictureInPicture()` e os outros blocos de código depois desse.

```
private void initYouTubePlayerView() {
    //inicializa a view do YouTubePlayerView
    youTubePlayerView = findViewById(R.id.youtube_player_view);
    
    //Adiciona o youTubePlayerView como observador da interface LifecycleObserver
    getLifecycle().addObserver(youTubePlayerView);

    //Chama o método que configura o Picture in Picture
    initPictureInPicture(youTubePlayerView);
    
    //Carrega o vídeo, passando o ID e os segundos da onde o vídeo inicia
    youTubePlayerView.addYouTubePlayerListener(new AbstractYouTubePlayerListener() {
        @Override
        public void onReady(@NonNull YouTubePlayer youTubePlayer) {
            youTubePlayer.loadVideo(videoId, 0);
        }
    });

}
```

Em seguida, é a configuração do [Picture in Picture](https://developer.android.com/guide/topics/ui/picture-in-picture). Primeiro, precisa criar um ícone e inicializá-lo. Em seguida, adicionar a ação do clique. Como o Picture in Picture só é suportado a partir do Android 8.0 Oreo, ele tem uma condicional para caso o usuário com uma versão menor clique no ícone e, caso não suporte, mostrará uma mensagem em um Dialog. Além disso, o PiP pode estar desativado em alguns aparelhos que têm pouca RAM.

```
private void initPictureInPicture(YouTubePlayerView youTubePlayerView) {
    //Inicializa e seta o ícone
    ImageView pictureInPictureIcon = new ImageView(this);
    pictureInPictureIcon.setImageDrawable(ContextCompat.getDrawable(this, R.drawable.ic_picture_in_picture));

    pictureInPictureIcon.setOnClickListener(new View.OnClickListener() {
        @Override
        public void onClick(View view) {
            //checa a versão do Android
            if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.N) {
                //checa se está habilitado
                boolean supportsPIP = getPackageManager().hasSystemFeature(PackageManager.FEATURE_PICTURE_IN_PICTURE);
                if (supportsPIP)
                    //chama o método nativo que gerencia o PiP
                    enterPictureInPictureMode();
            } else {
                new AlertDialog.Builder(getApplicationContext())
                        .setTitle("Can't enter picture in picture mode")
                        .setMessage("In order to enter picture in picture mode you need a SDK version >= N.")
                        .show();
            }
        }
    });
    //adiciona o ícone ao player
    youTubePlayerView.getPlayerUiController().addView(pictureInPictureIcon);
}
```

O último método lida com o comportamento do PiP quando ele está ativo, mostrando ou ocultando os outros controles do vídeo.

```
@Override
public void onPictureInPictureModeChanged(boolean isInPictureInPictureMode, Configuration newConfig) {
    super.onPictureInPictureModeChanged(isInPictureInPictureMode, newConfig);
    
    //Checa se está no modo PiP
    if (isInPictureInPictureMode) {
        //Entra no modo fullscreen e esconde a UI
        youTubePlayerView.enterFullScreen();
        youTubePlayerView.getPlayerUiController().showUi(false);
    } else {
        //Sai do modo fullscreen e mostra a UI
        youTubePlayerView.exitFullScreen();
        youTubePlayerView.getPlayerUiController().showUi(true);
    }
}
```

Depois disso, só fazer as chamadas no `onCreate`.

```
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    //remove barra de título, por conta do dialog
    supportRequestWindowFeature(Window.FEATURE_NO_TITLE);
    setContentView(R.layout.activity_video);

    //evita que a activity seja destruída se for clicado fora
    //é algo útil para a Dialog no geral, mas não nesse caso
    //this.setFinishOnTouchOutside(false);
    
    //pega os dados que vieram do RecyclerView e coloca em um videoId
    if (getIntent() != null && getIntent().getExtras() != null) {
        Musica musica = getIntent().getParcelableExtra(MUSICA_KEY);

        if(musica != null){
            videoId = musica.getVideoId();
        }
    }

    //inicializa o player
    initYouTubePlayerView();
}
```

***

- [Tutorial introdutório ao Android YouTube Player](https://medium.com/@soffritti.pierfrancesco/how-to-play-youtube-videos-in-your-android-app-c40427215230)
- [Documentação/ Github do Android Youtube Player](https://github.com/PierfrancescoSoffritti/android-youtube-player)
- [Um pouco sobre como manipular o PiP aqui](https://medium.com/androiddevelopers/making-magic-moments-with-picture-in-picture-e02964bf75ae)
