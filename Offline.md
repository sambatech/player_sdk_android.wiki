## Offline Playback

O Offline Playback do Samba Player tem como objetivo oferecer a capacidade do usuário realizar downloads de medias  e reproduzi-las quando o mesmo não tiver uma conexão com a internet disponível. Abaixo segue os passos necessários para utilizar essa feature.

### 1. Setup 

#### 1.1 Atualizar SDK SambaPlayer

Para utilizar o playback offline é necessário utilizar uma versão igual ou superior a "0.13.0-beta" do player:

```java
dependencies {
    implementation 'com.sambatech.player:sdk-android:0.13.3-beta'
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

> Caso SambaDownloadManager não seja inicializado, o SDK lançará uma RuntimeException quando qualquer método em SambaDownloadManager.getInstance() for invocado.

### 2. Download de Medias

#### 2.1 Criando uma SambaDownloadRequest

SambaDownloadRequest é uma classe que contém todos os dados necessários para a efetuação de um download no SDK, sendo o mesmo preenchido durante o fluxo de solicitação de download por parte do usuário. O primeiro passo para se solicitar um download é criar uma instância de SambaDownloadRequest passando o Project Hash e ID de uma media:

```java
 SambaDownloadRequest sambaDownloadRequest = new SambaDownloadRequest("Project Hash", "Media ID");
```

Caso se trate de uma solicitação de download de media protegida por DRM é necessário colocar o DRM token em SambaDownloadRequest:

```java
sambaDownloadRequest.setDrmToken("DRM token...");          
```


