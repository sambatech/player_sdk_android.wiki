1) Adicionar o repositório Maven e a dependência (build.gradle):
```java
repositories {
    maven {
        url 'https://dl.bintray.com/sambatech/maven'
    }
}
...
dependencies {
    compile 'com.sambatech.player:sdk-android:0.12.4-beta'
}
```
2) Instanciar o SambaPlayer (*interface* de SambaPlayer) em um View:
```xml
<com.sambatech.player.SambaPlayer
    android:id="@+id/samba_player"/>
```

3) Habilitar permissão para internet (AndroidManifest.xml):
```xml
<uses-permission android:name="android.permission.INTERNET"/>
```
4) (opcional) Adicionar listeners:
```java
SambaEventBus.subscribe(new SambaPlayerListener() {
	@Override
	public void onLoad(SambaEvent e) {...}

	@Override
	public void onPlay(SambaEvent e) {...}

	@Override
	public void onPause(SambaEvent e) {...}

	@Override
	public void onStop(SambaEvent e) {...}

	@Override
	public void onProgress(SambaEvent e) {...}

	@Override
	public void onFinish(SambaEvent e) {...}

	@Override
	public void onFullscreen(SambaEvent e) {...}

	@Override
	public void onFullscreenExit(SambaEvent e) {...}
         
  	@Override
	public void onDestroy(SambaEvent e) {...}

	@Override
	public void onCastConnect(SambaEvent e) {...}

	@Override
	public void onCastDisconnect(SambaEvent e) {...}

	@Override
	public void onCastPlay(SambaEvent e) {...}
 
	@Override
	public void onCastPause(SambaEvent e) {...}

	@Override
	public void onCastFinish(SambaEvent e) {...}        
  


});
```
5) Recuperar a instância do SambaPlayer, efetuar requisição da mídia, aguardar resposta da API (via callback) e reproduzir:
```java
player = (SambaPlayer)findViewById(R.id.samba_player);
SambaApi api = new SambaApi(this);
api.requestMedia(new SambaMediaRequest("34f07cf52fd85ccfc41a39bcf499e83b", "0632f26a442ba9ba3bb9067a45e239e2"), new SambaApiCallback() {
	@Override
	public void onMediaResponse(SambaMedia media) {
		player.setMedia(media);
		player.play();
	}
});
```
5.1) (opcional) É possível pré-carregar os dados das mídias utilizando uma sobrecarga do método `requestMedia`, entretanto deve-se considerar o fator "demora ao abrir aplicativo X melhor performance ao reproduzir". Para isso, basta recuperar a instância do SambaPlayer, efetuar requisição de N mídias, aguardar resposta da API (via callback), exibi-las em um View (e.g. ListView) e reproduzir:
```java
player = (SambaPlayer)findViewById(R.id.samba_player);
SambaApi api = new SambaApi(this);
api.requestMedia(new SambaMediaRequest[] {
	new SambaMediaRequest("986e07f70986265468eae1377424d171", "a7dd940fb617b7af746da3ed42c019e5"),
	new SambaMediaRequest("dc6d5bfa19c79d8f7903db43024bea3e", "ac1309d58f045e11375d9190dd055699"),
	...
}, new SambaApiCallback() {
	@Override
	public void onMediaListResponse(SambaMedia[] mediaList) {
		// adicionar a um ListView/ArrayAdapter, etc.
		ListView list = (ListView)findViewById(R.id.list);

		list.setAdapter(new ArrayAdapter<SambaMedia>(getContext(), 0, mediaList) {
			@Override
			public View getView(int position, View convertView, ViewGroup parent) {
				if (convertView == null)
					convertView = LayoutInflater.from(getContext()).inflate(R.layout.media_list_item, parent, false);

				SambaMedia media = this.getItem(position);
				// preencher view do item da lista
				...

				return convertView;
			}
		});

		list.setOnItemClickListener(new AdapterView.OnItemClickListener() {
			@Override
			public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
				player.setMedia((SambaMedia)parent.getAdapter().getItem(position));
				player.play();
			}
		});
	}
});
```
5.2) (opcional-beta) Recuperar a instância do SambaPlayer, prover os dados da mídia e reproduzir:
```java
player = (SambaPlayer)findViewById(R.id.samba_player);
SambaMedia media = new SambaMedia();
media.url = "http://url_da_midia...";
media.title = "Título da mídia";
media.theme = 0xFF996633;
...
player.setMedia(media);
player.play();
```

5.3) (opcional) Atributos de inicialização:
- autoFullscreenMode -> Habilita o modo landscape automático quando o usuário "deitar" o celular ( padrão: false )
- enableControls -> Exibe ou esconde os controles do player ( padrão: true ). Obs: Os botões centrais de play, pause e loading serão exibidos incondicionalmente.

Exemplo:
```xml
<com.sambatech.player.SambaPlayer
    app:enableControls="false"
    app:autoFullscreenMode="true"
    android:id="@+id/samba_player"/>
```
Observação: Você também pode desabilitar os controles a qualquer momento usando o método `setEnableControls(flag)` onde a flag é um Boolean indicando o estado dos controles.

5.4) (opcional) Mudar o protocolo das chamadas
- Por default nossas chamadas na API são em https. Se por algum motivo isso não for possível basta mudar antes de fazer a chamada em nossa api:
```java
SambaMediaRequest sbRequest = new SambaMediaRequest("986e07f70986265468eae1377424d171", "a7dd940fb617b7af746da3ed42c019e5");
SambaApiCallback callback = new SambaApiCallback() {
	@Override
	public void onMediaListResponse(SambaMedia[] mediaList) {
		// adicionar a um ListView/ArrayAdapter, etc.
		ListView list = (ListView)findViewById(R.id.list);

		list.setAdapter(new ArrayAdapter<SambaMedia>(getContext(), 0, mediaList) {
			@Override
			public View getView(int position, View convertView, ViewGroup parent) {
				if (convertView == null)
					convertView = LayoutInflater.from(getContext()).inflate(R.layout.media_list_item, parent, false);

				SambaMedia media = this.getItem(position);
				// preencher view do item da lista
				...

				return convertView;
			}
		});

		list.setOnItemClickListener(new AdapterView.OnItemClickListener() {
			@Override
			public void onItemClick(AdapterView<?> parent, View view, int position, long id) {
				player.setMedia((SambaMedia)parent.getAdapter().getItem(position));
				player.play();
			}
		});
	};
sbRequest.protocol = SambaMediaRequest.Protocol.HTTP;
api.requestMedia(sbRequest, callback);
```

5.5) (opcional) É possível desabilitar o ABR ( e definir um output inicial ) via código usando nosso método `play(boolean abrEnabled, int outputIndex)`:
```java
player = (SambaPlayer)findViewById(R.id.samba_player);
SambaMedia media = new SambaMedia();
media.url = "http://url_da_midia...";
media.title = "Título da mídia";
media.theme = 0xFF996633;
...
player.setMedia(media);
player.play(false, 0);
```
PS: O output inicial permite valores de 0 a 4 ( em ordem crescente de qualidade ) dependendo dos suportados pela mídia.

5.6) (opcional) É possível restringir os controles que serão exibidos no player. Basta utilizar o método `setHideControls()`:

```java
player.setHideControls(SambaPlayer.Controls.FULLSCREEN, SambaPlayer.Controls.PLAY); // retira o botão de fullscreen e play
```

5.7) (opcional) É possível colocar a URL de uma imagem (Thumb) para ser exibida em background durante a reprodução de áudios:

```java
player = (SambaPlayer)findViewById(R.id.samba_player);
SambaApi api = new SambaApi(this);
api.requestMedia(new SambaMediaRequest("34f07cf52fd85ccfc41a39bcf499e83b", "0632f26a442ba9ba3bb9067a45e239e2"), new SambaApiCallback() {
	@Override
	public void onMediaResponse(SambaMedia media) {
                if (media.isAudioOnly) {
                   media.thumbAudioURL = "http://url_da_imagem...";
                }
		player.setMedia(media);
		player.play();
	}
});
```

### Live
Para implementar uma transmissão ao vivo, basta especificar o ID do canal de live e informar o tipo de playback como live (terceiro parâmetro `true`) conforme exemplo abaixo:
```java
SambaMediaRequest request = new SambaMediaRequest("{player hash}", "{ID do canal de Live}", true);
```

Existe também a possibilidade de transmitir uma live externa (sem ID) e/ou adicionar URLs de fallback caso a primeira não esteja funcionando:
```java
SambaMediaRequest request = new SambaMediaRequest("{player hash}", null, null, "{URL principal da LIVE}",
	new String[]{ //OPCIONAL
		"{URL 1 de Backup da LIVE}",
		"{URL 2 de Backup da LIVE}"
});
```

### Chromecast
Para habilitar o Chromecast no `SambaPlayer`, efetue as seguintes configurações:


Na Activity ao qual se utiliza o Player, obter uma instância do objeto "SambaCast" no método "onCreate":

```java
private SambaCast sambaCast;

protected void onCreate(Bundle savedInstanceState) {
	...
	sambaCast = new SambaCast(this); // Sempre obter o objeto "SambaCast" dentro do método "onCreate" de uma "Activity"
}
protected void onResume() {
	...
	sambaCast.notifyActivityResume();
}
protected void onPause() {
	...
	sambaCast.notifyActivityPause();

	// pauses player when pausing activity, unless when casting,
	// otherwise casting would get paused.
	if (player != null && player.hasStarted() && !sambaCast.isCasting())
		player.pause();
}
```
Em seguida, basta habilitar o suporte ao Chromecast no player informando a instância do `SambaCast`:
```java
sambaPlayer.setSambaCast(sambaCast);
```
O botão de cast deverá ser exibido no canto superior direito do player desde que um dispositivo Chromecast se encontre **ativo** e na **mesma rede local** que o dispositivo rodando a app.

### Google Play Services
Para o devido funcionamento das integrações com **Chromecast** e com **DFP**, é necessário que o Android OS tenha a versão do Google Play Services (GPS) instalada e atualizada (atualmente **11.0.2**). Deste modo, recomendamos verificar esta dependência no início da aplicação, dando oportunidade ao usuário de atualizá-la antes de usar o app (mesma abordagem do app do Gmail).

Caso o GPS esteja desatualizado, o app iniciará e solicitará a atualização ao usuário:

![screenshot_2017-05-23-15-50-58](https://cloud.githubusercontent.com/assets/484062/26375343/e9198dea-3fde-11e7-83a9-cc7889a18531.jpg)

Em seguida, ele será redirecionado ao app do Google Play Store onde ele deve pressionar o botão "Atualizar" e autorizar as permissões requeridas:

![screenshot_2017-05-23-15-47-57](https://cloud.githubusercontent.com/assets/484062/26375341/e8d88304-3fde-11e7-92d0-8b000e1d0146.jpg)
![screenshot_2017-05-23-15-48-18](https://cloud.githubusercontent.com/assets/484062/26375344/e91e0136-3fde-11e7-9c07-08c9b4d02477.jpg)
![screenshot_2017-05-23-15-48-25](https://cloud.githubusercontent.com/assets/484062/26375342/e901518a-3fde-11e7-99ce-bceaa839a666.jpg)

E, ao retornar ao app após o término da atualização, ele deverá ser redirecionado para a tela inicial normalmente.

Abaixo está sendo criada uma `Activity` registrada como *launcher* no "AndroidManifest.xml":
```xml
<activity android:name=".activities.PrepareActivity">
	<intent-filter>
		<action android:name="android.intent.action.MAIN"/>
		<category android:name="android.intent.category.LAUNCHER"/>
	</intent-filter>
</activity>
```
E onde a verificação deverá ser efetuada no método `onResume()` e, em caso de sucesso (GPS atualizado), a tela inicial é carregada e o `Activity` de configuração é finalizado:
```java
/**
 * Activity to prepare the environment to run the app.
 */
public final class PrepareActivity extends Activity {

	private static final String TAG = "PrepareActivity";

	@Override
	protected void onResume() {
		super.onResume();
		checkAndUpdateGPSIfNeeded();
	}

	/**
	 * Verify whether Google Play Services (GPS) is up-to-date or try to update it otherwise.
	 */
	private void checkAndUpdateGPSIfNeeded() {
		GoogleApiAvailability apiAvailability = GoogleApiAvailability.getInstance();
		int status = apiAvailability.isGooglePlayServicesAvailable(this);

		Log.i(TAG, "checkAndUpdateGPSIfNeeded: " + apiAvailability.getErrorString(status));

		if (status == ConnectionResult.SUCCESS) {
			startActivity(new Intent(PrepareActivity.this, MainActivity.class));
			finish();
			return;
		}

		// update GPS to latest version
		Dialog errorDialog = apiAvailability.getErrorDialog(this, status, 0);
		errorDialog.setCancelable(false);
		errorDialog.show();
	}
}
```

Para maiores informações visite a [documentação oficial do Android](https://developers.google.com/android/guides/setup).

### Dicas de uso
#### Fullscreen
Quando o Player entra em modo tela cheia, ele maximiza suas dimensões de acordo com o tamanho disponível da `Activity` na tela. Com isto, deve-se tomar o cuidado para que demais elementos da sua tela não sobreponham o Player nesse momento.

Uma sugestão para evitar este comportamento seria utilizar os _listeners_ `onFullscreen()` e `onFullscreenExit()` para ocultar e exibir os demais elementos da sua tela. Outra forma seria sempre alinhar os demais elementos acima ou abaixo em relação ao Player. Desta forma, não ocorrerá nenhuma sobreposição de elementos.

### Planos futuros
#### Velocidade de reprodução (playback)
O SambaPlayer SDK para Android ainda não possui suporte a este recurso, pois é um recurso [disponível somente a partir da API 23](https://developer.android.com/reference/android/media/PlaybackParams.html#setSpeed(float)) do Android. Como garantimos o suporte desde a API 17, não disponibilizamos deste recurso no momento.

Como plano de ação, estaremos realizando a atualização do ExoPlayer (v1 para v2) em breve, que é o reprodutor de mídias utilizado internamente. Deste modo, será possível adicionar este e diversos outros recursos sem deixar de garantir o suporte à API 17.