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
                        
                        drmRequest.setToken("drm token...") // set Token when is new Samba DRM
		}
		// regular media
		else {
			// load player with media
		}
	}
});
```
## Verificação de Jailbreak
Permite bloquear a reprodução de uma mídia em dispositivos com _jailbreak/rooted_.
```java
SambaMediaConfig media = ...;
media.blockIfRooted = true;
```