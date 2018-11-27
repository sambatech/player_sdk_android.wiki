## Offline Playback

O Offline Playback do Samba Player tem como objetivo oferecer a capacidade do usuário realizar downloads de medias  e reproduzi-las quando o mesmo não tiver uma conexão com a internet disponível. O escopo abaixo é abrangido pela feature:

- Download de medias dos tipos:
   - Dash
   - HLS
   - Progressive (mp3, mp4, srt, etc.)

- Funcionalidades Básicas:
   - Fornecimento das resoluções existentes para download e o seu respectivo tamanho em MB 
   - Realizar Download
   - Fornecimento do status atual do download
   - Cancelar Download
   - Cancelar Todos Downloads em Andamento
   - Pausar ou Reiniciar Todos Downloads em Andamento
   - Apagar uma media baixada
   - Apagar todas as medias baixadas
   - Verificação se uma media está sendo baixada ou já foi baixada
   - Listagem de todas as medias baixadas
   - Playback offline de medias

 - Funcionalidades Avançadas:
    - Pausa e Reinício automático dos Downloads quando existe falha de conexão 
    - Download de apenas Áudio, caso o usuário queira, de medias no formato Dash
    - Enfileiramento de Downloads Pendentes
    - Gerenciamento de Downloads mesmo com o App completamente fechado
    - Download de legendas, podendo o usuário selecionar quais ele quer baixar

 - Funcionalidades DRM:
    - Download de Licenças para playback offline
    - Gerenciamento de expiração de licenças durante grandes períodos de inatividade
    - Playback offline de medias protegidas
    - Ocultamento de imagem do video durante screenshots e/ou espelhamento de tela para medias protegidas (online ou offline)



Abaixo segue os passos necessários para utilizar o Offline Playback:

### 1. Setup 

#### 1.1 Atualizar SDK SambaPlayer

Para utilizar o playback offline é necessário utilizar uma versão igual ou superior a "0.13.0-beta" do player:

```java
dependencies {
    implementation 'com.sambatech.player:sdk-android:0.13.0-beta'
}
```

#### 1.2 Inicializar SambaDownloadManager na Classe Application do projeto

No SDK do Samba Player, todos os fluxos e verificações relacionadas com downloads são realizadas através da instância única("**SambaDownloadManager.getInstance()**") de SambaDownloadManager. Para que o SDK trabalhe de forma correta é necessário inicializar o gerenciador de downloads no método "**onCreate()**" da classe Application da aplicação como no exemplo abaixo:

```java
public class MainApplication extends Application {
    ...

    @Override
    public void onCreate() {
        super.onCreate();

        ...

	SambaDownloadManager.getInstance().init(this);
    }
}

```

> **Caso SambaDownloadManager não seja inicializado, o SDK lançará uma RuntimeException quando qualquer método em SambaDownloadManager.getInstance() for invocado.**

### 2. Download de Medias

#### 2.1 Realizando downloads de Medias

Para efetuar downloads através de SambaDownloadManager é necessário antes solicitar as informações disponíveis da determinada media, como resoluções disponíveis para download e seus tamanhos em MB,  podendo, quando disponibilizadas essas informações, ser construída uma interface gráfica para o usuário selecionar o que deseja baixar. Após o usuário selecionar o que deseja o download pode ser realizado. 

##### 2.1.1 Criando uma SambaDownloadRequest

SambaDownloadRequest é uma classe que contém todos os dados necessários para a efetuação de um download no SDK, sendo a mesmo preenchido durante o fluxo de solicitação de download por parte do usuário. O primeiro passo para se solicitar um download é criar uma instância de SambaDownloadRequest passando o Project Hash e ID de uma media:

```java
 SambaDownloadRequest sambaDownloadRequest = new SambaDownloadRequest("Project Hash", "Media ID");
```

Caso se trate de uma solicitação de download de media protegida por DRM é necessário colocar o DRM token em SambaDownloadRequest:

```java
 sambaDownloadRequest.setDrmToken("DRM token...");          
```

##### 2.1.2 Preparando um download

Após criar uma SambaDownloadRequest é necessário preparar o download, que é o processo onde se obtém os dados da média ao qual se quer baixar, como resoluções e seus tamanhos em MB, legendas(quando houver), faixas de áudio separadas(quando houver), etc. A solicitação das informações é feita através do método "SambaDownloadManager.getInstance().prepareDownload()" passando a "SambaDownloadRequest" criada no passo anterior como primeiro parâmetro e um callback do tipo "SambaDownloadRequestListener" como segundo:

```java

            SambaDownloadManager.getInstance().prepareDownload(sambaDownloadRequest, new SambaDownloadRequestListener() {
                @Override
                public void onDownloadRequestPrepared(SambaDownloadRequest sambaDownloadRequest) {
                    progressContainer.setVisibility(View.GONE);
                    buildDialog(sambaDownloadRequest);
                }

                @Override
                public void onDownloadRequestFailed(Error error, String msg) {
                    progressContainer.setVisibility(View.GONE);
                    AlertDialog.Builder builder = new AlertDialog.Builder(OfflineActivity.this)
                            .setTitle("Aviso")
                            .setMessage("Erro ao requisitar o Download.")
                            .setPositiveButton(android.R.string.ok,null);


                    builder.create().show();
                }
            });

```

O callback "SambaDownloadRequestListener" possui dois métodos que são invocados dependendo do resultado da preparação de um download:

```java
public void onDownloadRequestPrepared(SambaDownloadRequest sambaDownloadRequest) 
```
É chamado quando a preparação do download obteve sucesso e uma SambaDownloadRequest é retornada via parâmetro contendo dados da media em questão:

```java
public void onDownloadRequestFailed(Error error, String msg) 
```
É chamado quando a preparação do download falhou sucesso.

##### 2.1.3 Manipulando uma SambaDownloadRequest

Após a preparação de um download, a SambaDownloadRequest retornada pelo callback "onDownloadRequestPrepared(SambaDownloadRequest sambaDownloadRequest)" já possui as informações necessárias para o usuário iniciar um download. Abaixo os atributos da classe com as respectivas descrições:

```java
public class SambaDownloadRequest {

    private String mediaId; // ID da media para download
    private String projectHash; // Project Hash da media para download
    private String drmToken; // DRM token para medias protegidas

    // Atributos preenchidos após preparação do download
    private SambaMedia sambaMedia; // Instância de SambaMedia para o ID passado em "mediaId"

    private List<SambaTrack> sambaVideoTracks; // Lista de resoluções de video disponíveis para download representadas por SambaTrack
    private List<SambaTrack> sambaAudioTracks; // Lista de faixas de audio disponíveis para download representadas por SambaTrack
    private List<SambaSubtitle> sambaSubtitles; // Lista de legendas disponíveis para download representadas por SambaSubtitle

    // Atributos que devem ser preenchidos para se iniciar o download
    private List<SambaTrack> sambaTracksForDownload; // Lista de resoluções de video ou faixas de áudio para se efetuar o download
    private List<SambaSubtitle> sambaSubtitlesForDownload; // Lista de legendas para se efetuar o download

}
```

> **Cada um dos atributos de SambaDownloadRequest devem ser acessados por seus respectivos getters e setters quando necessário**

###### 2.1.3.1 SambaTrack

A classe SambaTrack representa uma resolução ou uma faixa de áudio que está disponível para download. Abaixo a descrição dos atributos:

```java
public class SambaTrack {

    private String title; // Título padrão para a track. Ex: "1920 x 1080"
    private Double sizeInMB; // Tamanho da track em MB
    private int width; // tamanho da largura da resolução da track, quando video. Ex: 1920
    private int height; // tamanho da altura da resolução da track, quando video. Ex: 1080
    private boolean isAudio; // Informa se uma track é faixa de áudio ou não
}
```

> **Cada um dos atributos de SambaTrack devem ser acessados por seus respectivos getters e setters quando necessário**

O método "toString()" de SambaTrack retorna Strings no formato "1920 x 1080 - 3526,97 MB" quando video e "inglês, Estéreo - 1,50 MB" quando aúdio. 


Através de SambaTrack é possível construir uma interface para o usuário selecionar qual resolução o mesmo deseja baixar mostrando o tamanho que a mesma ocupará na memória. Abaixo um exemplo de layout:

![Resolutions Dialog](https://i.imgur.com/MZZ6o59.png)


> **É possível que o usuário baixe mais de uma resolução de uma media, porém é altamente recomendado a criação de uma interface em que o mesmo possa selecionar apenas uma, com isso, há economia de recursos no aparelho do usuário.**

###### 2.1.3.2 SambaSubtitle

A classe SambaTrack representa uma legenda que está disponível para download. Abaixo a descrição dos atributos:

```java
public class SambaSubtitle {
    private String title; // Título da legenda. Ex: Português Brasil
}
```

> **Cada um dos atributos de SambaSubtitle devem ser acessados por seus respectivos getters e setters quando necessário**

##### 2.1.4 Iniciando o download

Para iniciar um download basta invocar para o método "SambaDownloadManager.getInstance().performDownload(actualDownloadRequest);" passando a SambaDownloadRequest preparada com o campo "sambaTracksForDownload" preenchido através do seu setter. Abaixo um exemplo quando um click de uma Dialog que exibe as resoluções existentes é invocado:

```java

    @Override
    public void onClick(DialogInterface dialogInterface, int i) {

        List<SambaTrack> selectedTracks = new ArrayList<>();
        for (int j = 0; j < tracksDialogList.getChildCount(); j++) {
            if (tracksDialogList.isItemChecked(j)) {
                selectedTracks.add((SambaTrack) tracksAdapter.getItem(j));
            }
        }

        actualDownloadRequest.setSambaTracksForDownload(selectedTracks);
        actualDownloadRequest.enableAllSubtitlesForDownload(); // Habilita o download de todas legendas existentes
        SambaDownloadManager.getInstance().performDownload(actualDownloadRequest);

    }
```

O método "enableAllSubtitlesForDownload()" de SambaDownloadRequest informa ao SDK que é para baixar todas as legendas da media em questão caso existam.

Após o inicio do Download uma notificação de progresso será mostrada na gaveta de notificações do Android:

![Notification Progress](https://i.imgur.com/SJOrjDq.png) 

Após a conclusão do download uma notificação de conclusão será exibida:

![Completed Notification](https://i.imgur.com/UiqAnRx.png)

Caso o download tenha legendas associadas, a mesmas serão baixadas ao final do download da media e será mostrada uma notificação de conclusão:

![Subtitle Notification](https://i.imgur.com/XfXzOeP.png)

##### 2.1.5 Configurando notificações de download

Através de SambaDownloadManager é possível a colocar uma PendingIntent que deve ser acionada quando o usuário clicar em notificações de download na gaveta de notificações. Para isso basta chamar o método "setPendingIntentForDownloadNotifications" passando a PendingIntent como parâmetro.

```java

 SambaDownloadManager.getInstance().setPendingIntentForDownloadNotifications(mPendingIntent);

```

> **Caso nenhuma PendingIntent seja passada para SambaDownloadManager as notificações abrirão a Activity com intent-filter que contém  a category igual a "android.intent.category.LAUNCHER".**

#### 2.2 Escutando status de downloads

Através de SambaDownloadManager é possível obter status de downloads durante os seus progressos, para isso basta adicionar uma implementação de SambaDownloadListener:

```java
public interface SambaDownloadListener {
    void onDownloadStateChanged(DownloadState downloadState);
}
```

o callback "void onDownloadStateChanged(DownloadState downloadState);" é invocado toda vez que um status de download muda na aplicação, seja o status de um download que está sendo executado, seja para os downloads que estão em fila esperando para iniciarem.

##### 2.2.1 Adicionando e removendo SambaDownloadListener

Para adicionar um SambaDownloadListener basta invocar o método "SambaDownloadManager.getInstance().addDownloadListener(listener);" e para remover o método "SambaDownloadManager.getInstance().removeDownloadListener(listener);". Abaixo o exemplo em uma Activity:

```java

public class OfflineActivity extends AppCompatActivity implements SambaDownloadListener {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        ...

        SambaDownloadManager.getInstance().addDownloadListener(this);
    }

    @Override
    public void onDownloadStateChanged(DownloadState downloadState) {

        ...

    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        ...

        SambaDownloadManager.getInstance().removeDownloadListener(this);
    }

}

```

> **É altamente recomendado sempre adicionar os SambaDownloadListener`s no método "onCreate()" e remover no método "onDestroy()" de Activities ou Fragments.**


##### 2.2.2 Obtendo o estado de um download através de DownloadState

Ao ser invocado, o callback "public void onDownloadStateChanged(DownloadState downloadState)" retorna uma instância de DownloadState que é uma classe responsável pro fornecer dados de downloads que estão em andamento. Abaixo da descrição dos atributos e da enumeração State que faz parte do contexto:

```java

public class DownloadState {

    public float downloadPercentage; // Fornece a porcentagem atual do download, podendo ser de 0.0 a 100.0
    public DownloadData downloadData; // Objeto que fornece dados complementares sobre o download, incluindo o id da Samba Media ao qual está relacionado. (Descrição no tópico 2.2.2.1)
    public State state; // Fornece o estado atual do download em questão

    public enum State { // Enumeração que representa um estado de um download
        WAITING, // O download está na fila aguardando para ser iniciado, ou está pausado por falta de conexão
        COMPLETED, // O download foi completado
        CANCELED, // O download foi cancelado
        IN_PROGRESS, // O download está em progresso
        FAILED, // O download falhou
        DELETED // O download foi deletado
    }

}

```

###### 2.2.2.1 A classe DownloadData

A classe DownloadData é responsável por fornecer dados essenciais e complementares de downloads que estão em andamento ou na fila de downloads a ser realizados. Abaixo a descrição dos atributos:

```java
public class DownloadData {

    private String mediaId; // ID da Samba Media ao qual o download está relacionado
    private String mediaTitle; // Título da Samba Media que está em download
    private Double totalDownloadSizeInMB; // Tamanho total do download in MB
    private SambaMediaConfig sambaMedia; // Instância de SambaMedia ao qual o download está relacionado
    private SambaSubtitle sambaSubtitle; // Instância de SambaSubtitle relacionado ao download. Se esse atributo dor diferente de null, o download em questão se trata de um download de legenda.

}

```

> **Cada um dos atributos de DownloadData devem ser acessados por seus respectivos getters e setters quando necessário**


#### 2.2 Gerenciando downloads

Através de SambaDownloadManager é possível efetuar diversas operações relacionadas a downloads, como cancelar, pausar todos, deletar, etc.

##### 2.2.1 Cancelando todos os downloads em andamento ou em fila

Para cancelar todos os downloads em andamento basta invocar o método "cancelAllDownloads()" em SambaDownloadManager:

```java

SambaDownloadManager.getInstance().cancelAllDownloads();

```

##### 2.2.2 Cancelando um download em andamento ou em fila

Para cancelar um download em andamento basta invocar o método "cancelDownload()" em SambaDownloadManager passando o id da media:

```java

 if (SambaDownloadManager.getInstance().isDownloading(mediaID)) {

    SambaDownloadManager.getInstance().cancelDownload(mediaID);
  
 }

```

> **O método "isDownloading(mediaID)" pode ser utilizado para verificar se uma media está sendo baixada**

##### 2.2.3 Deletando todos os downloads

Para deletar todos os downloads basta invocar o método "deleteAllDownloads()" em SambaDownloadManager:

```java

SambaDownloadManager.getInstance().deleteAllDownloads();

```

##### 2.2.4 Deletando um download

Para deletar um download em andamento basta invocar o método "deleteDownload()" em SambaDownloadManager passando o id da media:

```java

if (SambaDownloadManager.getInstance().isDownloaded(mediaID)) {

   SambaDownloadManager.getInstance().deleteDownload(mediaID);
    
}

```

> **O método "isDownloaded(mediaID)" pode ser utilizado para verificar se uma media já foi baixada**

##### 2.2.5 Pausando e reiniciando todos os downloads

Para pausar todos os downloads basta invocar o método "stopAllDownloads()"

```java

SambaDownloadManager.getInstance().stopAllDownloads();

```

E para reiniciar todos os downloads basta invocar o método "startStoppedDownloads()"

```java

SambaDownloadManager.getInstance().startStoppedDownloads();

```
> **Os Downloads serão reiniciados do ponto onde pararam.**

### 3. Medias Offline

#### 3.1 Obtendo todas as medias que estão baixadas

Para obter todas as medias que estão baixadas basta chamar o método "getDownloadedMedias()" em SambaDownloadManager:

```java

   List<SambaMedia> medias = SambaDownloadManager.getInstance().getDownloadedMedias();

```

#### 3.2 Obtendo uma media que está baixada

Para obter uma as media que está baixada basta chamar o método "getDownloadedMedia()" em SambaDownloadManager passando o id da media como parametro:

```java

   SambaMedia media = SambaDownloadManager.getInstance().getDownloadedMedia(mediaID);

```

> **O método getDownloadedMedia() retorna null caso a media não tenha sido baixada**

#### 3.3 Reproduzindo uma media offline

Para reproduzir uma media é necessário primeiro verificar se mesma está baixada através do método "isDownloaded(mediaID)" de SambaDownloadManager, e caso sim, chamar a o método "prepareOfflineMedia()" em uma instancia de SambaApi passando uma SambaMedia offline como primeiro parâmetro e um SambaApiCallback como segundo. O código abaixo mostra como deve ser a reprodução de uma media offline:

```java

    @Override
    public void onMediaClicked(final MediaInfo mediaInfo, View view) {


        SambaApi api = new SambaApi(this, ""); // Criar uma instância de SambaApi

        if (SambaDownloadManager.getInstance().isDownloaded(mediaID)) { // Verificar se a media está baixada

            SambaMedia sambaMedia = SambaDownloadManager.getInstance().getDownloadedMedia(mediaID); // Obter a instância da media offline

            // Caso seja uma media protegida por DRM, é necessário atribuir um token válido para a mesma antes da preparação da media para a reprodução.
            SambaMediaConfig mediaConfig = (SambaMediaConfig) sambaMedia;
            if (mediaConfig.drmRequest != null) {
                DrmRequest drmRequest = mediaConfig.drmRequest;
                drmRequest.setToken(drmToken); // Token válido
            }

           
            api.prepareOfflineMedia(sambaMedia, new SambaApiCallback() {
                @Override
                public void onMediaResponse(SambaMedia media) { // Invocado quando a media offline estiver pronta para ser executada

                    // Neste ponto a media offline está pronta para reprodução
                    sambaPlayer.setMedia(media);
                    sambaPlayer.play();

                }

                @Override
                public void onMediaResponseError(Exception e, SambaMediaRequest request) { // Invocado caso ocorra algum erro na preparação da media offline
                    super.onMediaResponseError(e, request);
                }
            });


        } else { // Caso a media não esteja baixada a reprodução é pelo método comum
  
            api.requestMedia(new SambaMediaRequest(mediaInfo.getProjectHash(), mediaID), new SambaApiCallback() {
                @Override
                public void onMediaResponse(SambaMedia media) {

                    SambaMediaConfig mediaConfig = (SambaMediaConfig) media;

                    if (mediaConfig.drmRequest != null) {
                        DrmRequest drmRequest = mediaConfig.drmRequest;

                        drmRequest.setToken(drmToken);
                    }

                    sambaPlayer.setMedia(media);
                    sambaPlayer.play();
                }
            });
        }

    }

```


> **Caso o tempo da licença DRM expire e o usuário não tenha acesso a internet, a media protegida ficará bloqueada, necessitando uma renovação online da licença.**

### 4. Sample App

O Sample App do SDK Android do Samba Player possui um exemplo detalhado da utilização do Offline Playback. A maioria os recursos abordados acima podem ser vistos na OfflineActivity presente no projeto:
[OfflineActivity](https://github.com/sambatech/player_sdk_android/blob/master/sample/src/main/java/com/sambatech/sample/activities/OfflineActivity.java)
