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