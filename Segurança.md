### Compatibilidade
Para uso do DRM a versão mínima suportada pelo SDK Android é a **4.3+** (API 18 - Jelly Bean).

_**Obs:** Para configurações mais detalhadas de uma mídia, é necessário utilizar a entidade `SambaMediaConfig` e não `SambaMedia` que possui apenas configurações básicas._

## DRM
Configuração para mídias com segurança por DRM.
```java
SambaApi api = new SambaApi(...);
api.requestMedia(new SambaMediaRequest(...), new SambaApiCallback() {
	@Override
	public void onMediaResponse(SambaMedia media) {
		if (media == null) return;

		SambaMediaConfig mediaConfig = (SambaMediaConfig)media;

		// DRM media
		if (mediaConfig.drmRequest != null) {
			DrmRequest drmRequest = mediaConfig.drmRequest;
			// send session ID
			drmRequest.addLicenseParam("SessionId", "...");
			// send unique identifier of session
			drmRequest.addLicenseParam("Ticket", "...");
			// load player with media
                        
                        drmRequest.setToken("drm token...") // Set token when is new Samba DRM
		}
		// regular media
		else {
			// load player with media
		}
	}
});
```

## DRM Offline

Configuração de SambaDownloadRequest durante fluxo de realização de download de media com segurança por DRM.

```java

SambaDownloadRequest sambaDownloadRequest = new SambaDownloadRequest("Project Hash", "Media ID");
sambaDownloadRequest.setDrmToken("DRM token..."); 

```

Ver mais em: 
[Criando uma SambaDownloadRequest](https://github.com/sambatech/player_sdk_android/wiki/Offline#211-criando-uma-sambadownloadrequest)


Configuração de uma media offline protegida por DRM durante fluxo de reprodução.

```java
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


        }
```

Ver mais em: 
[Reproduzindo uma media offline](https://github.com/sambatech/player_sdk_android/wiki/Offline#33-reproduzindo-uma-media-offline)


## Verificação de Jailbreak
Permite bloquear a reprodução de uma mídia em dispositivos com _jailbreak/rooted_.
```java
SambaMediaConfig media = ...;
media.blockIfRooted = true;
```