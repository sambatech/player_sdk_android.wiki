### Dependências
- IMA SDK: **3.7.4**
- GPS (Google Play Services): 11.0.2

O aplicativo deve garantir que o SO Android tenha o GPS (Google Play Services) instalado e com a **mesma versão**: https://github.com/sambatech/player_sdk_android/wiki/Guia-de-uso#google-play-services

### Configurações possíveis através dos dados da mídia
- **Timeout** de carregamento do VAST
- Número máximo de **redirects** de VAST
- Habilitar/Desabilitar modo **debug**
- Todas [configurações de **exibição**](https://developers.google.com/interactive-media-ads/docs/sdks/android/v3/api/reference/com/google/ads/interactivemedia/v3/api/AdsRenderingSettings) dos anúncios

### Exemplos
Após a resposta de uma requisição de mídia ou de posse da instância de `SambaMedia`, é possível efetuar diversas configurações para restringir ou otimizar a entrega de anúncios.
```java
final AdsSettings settings = new AdsSettings(10f, 5);

settings.rendering.setMimeTypes(Arrays.asList("text/html", "video/mpeg", "image/jpeg"));
settings.rendering.setBitrateKbps(200000);
settings.debugMode = true;
media.adsSettings = settings;

player.setMedia(media);
```