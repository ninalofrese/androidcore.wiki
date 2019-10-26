No app SweetMusic, existia a necessidade de mostrar os vídeos de cada música enviada pela API. Como a API oferece os vídeos do youtube, pensei em colocá-lo em um dialog ativado por um botão no RecyclerView e permitir o Picture in Picture, para que o usuário pudesse fazer outras coisas no celular sem interromper a música.

O que segue abaixo é como eu apliquei ele para atender este projeto.

## A API

Primeiro, a versão da API para rodar o [Android Youtube Player](https://github.com/PierfrancescoSoffritti/android-youtube-player) precisa ser pelo menos a 17. Por isso, precisa mudar no `build.gradle` da application o `minSdkVersion` para 17.

No mesmo arquivo, implementar a API:

```
implementation 'com.pierfrancescosoffritti.androidyoutubeplayer:core:10.0.5'
```

## As Views

Primeiro, criei uma activity para abrigar o video player.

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



- [Tutorial introdutório ao Android YouTube Player](https://medium.com/@soffritti.pierfrancesco/how-to-play-youtube-videos-in-your-android-app-c40427215230)
- [Documentação/ Github do Android Youtube Player](https://github.com/PierfrancescoSoffritti/android-youtube-player)