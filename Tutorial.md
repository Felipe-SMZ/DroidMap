# Tutorial — DroidMap: App Android de Mapas com OSMDroid e Kotlin

**Autor:** Felipe Shimizu  
**Repositório:** [github.com/Felipe-SMZ/DroidMap](https://github.com/Felipe-SMZ/DroidMap)  
**Tecnologias:** Kotlin · Android SDK (API 24+) · OSMDroid 6.1.18  

---

## Sumário

1. [Introdução](#1-introdução)
2. [Pré-requisitos](#2-pré-requisitos)
3. [Criando o projeto no Android Studio](#3-criando-o-projeto-no-android-studio)
4. [Adicionando a dependência OSMDroid](#4-adicionando-a-dependência-osmdroid)
5. [Configurando as permissões no AndroidManifest](#5-configurando-as-permissões-no-androidmanifest)
6. [Solicitando permissão de localização em runtime](#6-solicitando-permissão-de-localização-em-runtime)
7. [Configurando o MapView no layout XML](#7-configurando-o-mapview-no-layout-xml)
8. [Inicializando o mapa no Activity](#8-inicializando-o-mapa-no-activity)
9. [Exibindo a localização GPS do usuário](#9-exibindo-a-localização-gps-do-usuário)
10. [Adicionando um marcador (Marker)](#10-adicionando-um-marcador-marker)
11. [Adicionando múltiplos marcadores com lista](#11-adicionando-múltiplos-marcadores-com-lista)
12. [Busca de endereços com Geocoder](#12-busca-de-endereços-com-geocoder)
13. [InfoWindow ao tocar em um marcador](#13-infowindow-ao-tocar-em-um-marcador)
14. [Desenhando uma rota com Polyline](#14-desenhando-uma-rota-com-polyline)
15. [Testando o aplicativo](#15-testando-o-aplicativo)
16. [Considerações finais](#16-considerações-finais)

---

## 1. Introdução

Este tutorial descreve o desenvolvimento de um aplicativo Android chamado **DroidMap**, construído com a linguagem **Kotlin** e a biblioteca de mapas open source **OSMDroid**, baseada no projeto **OpenStreetMap**.

O objetivo é demonstrar, passo a passo, como integrar mapas interativos em um app Android sem depender de APIs pagas (como o Google Maps Platform), cobrindo desde a configuração inicial do projeto até funcionalidades avançadas como busca de endereços, múltiplos marcadores e desenho de rotas.

### Por que OSMDroid?

- **Gratuito e open source** — sem necessidade de chave de API paga
- **Dados do OpenStreetMap** — mapa colaborativo e atualizado globalmente
- **Flexível** — suporta tiles offline, marcadores customizados, overlays e rotas
- **Amplamente utilizado** em aplicações acadêmicas e comerciais

---

## 2. Pré-requisitos

Antes de iniciar, certifique-se de ter instalado e configurado:

| Requisito | Versão recomendada |
|---|---|
| Android Studio | Hedgehog 2023.1.1 ou superior |
| JDK | 17 |
| Android SDK | API 24 (Android 7.0) ou superior |
| Kotlin | 1.9+ (configurado automaticamente pelo Android Studio) |

> **📸 Print 1 — Sugerido:** Captura da tela inicial do Android Studio mostrando a versão instalada (Help > About).

---

## 3. Criando o projeto no Android Studio

1. Abra o **Android Studio**
2. Clique em **New Project**
3. Selecione o template **Empty Activity**
4. Preencha as configurações:

| Campo | Valor |
|---|---|
| Name | `DroidMap` |
| Package name | `com.example.droidmap` |
| Save location | diretório de sua preferência |
| Language | **Kotlin** |
| Minimum SDK | **API 24 ("Nougat")** |

5. Clique em **Finish** e aguarde o projeto ser criado e o Gradle sincronizar

> **📸 Print 2 — Obrigatório:** Captura da tela de configuração do projeto com os campos preenchidos conforme a tabela acima, antes de clicar em Finish.

> **📸 Print 3 — Obrigatório:** Captura da IDE após a criação, mostrando a estrutura de pastas do projeto na aba **Project** (à esquerda) e o arquivo `MainActivity.kt` aberto.

---

## 4. Adicionando a dependência OSMDroid

Com o projeto criado, é necessário adicionar a biblioteca OSMDroid ao arquivo de configuração do Gradle.

1. No painel **Project**, navegue até `app > build.gradle` (o arquivo do módulo, não do projeto)
2. Localize o bloco `dependencies { }` e adicione as seguintes linhas:

```kotlin
dependencies {
    // ... outras dependências existentes ...

    implementation("org.osmdroid:osmdroid-android:6.1.18")
}
```

3. Após editar, clique no botão **Sync Now** que aparece no banner amarelo no topo do editor

> **📸 Print 4 — Obrigatório:** Captura do arquivo `build.gradle` aberto no editor com a linha da dependência OSMDroid adicionada e o banner **"Gradle files have changed"** com o botão **Sync Now** visível no topo.

> **📸 Print 5 — Obrigatório:** Captura após a sincronização concluída com sucesso, mostrando a mensagem **"Gradle sync finished"** na barra inferior do Android Studio.

---

## 5. Configurando as permissões no AndroidManifest

O aplicativo precisa declarar as permissões que utilizará. Abra o arquivo `AndroidManifest.xml` localizado em `app > src > main > AndroidManifest.xml` e adicione as seguintes permissões **antes** da tag `<application>`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Permissão para carregar os tiles do mapa via internet -->
    <uses-permission android:name="android.permission.INTERNET" />

    <!-- Permissões de localização GPS -->
    <uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
    <uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />

    <!-- Cache de tiles no armazenamento (necessário até Android 9) -->
    <uses-permission
        android:name="android.permission.WRITE_EXTERNAL_STORAGE"
        android:maxSdkVersion="29" />

    <application
        ...>
    </application>

</manifest>
```

> **📸 Print 6 — Obrigatório:** Captura do arquivo `AndroidManifest.xml` aberto no editor com as quatro permissões visíveis antes da tag `<application>`.

---

## 6. Solicitando permissão de localização em runtime

A partir do Android 6.0 (API 23), permissões consideradas "perigosas" — como o acesso à localização — precisam ser solicitadas ao usuário em tempo de execução, além de estarem declaradas no Manifesto.

No arquivo `MainActivity.kt`, implemente a solicitação da permissão:

```kotlin
package com.example.droidmap

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat

class MainActivity : AppCompatActivity() {

    companion object {
        private const val REQUEST_LOCATION_PERMISSION = 1001
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        solicitarPermissaoLocalizacao()
    }

    private fun solicitarPermissaoLocalizacao() {
        if (ContextCompat.checkSelfPermission(
                this,
                Manifest.permission.ACCESS_FINE_LOCATION
            ) != PackageManager.PERMISSION_GRANTED
        ) {
            ActivityCompat.requestPermissions(
                this,
                arrayOf(Manifest.permission.ACCESS_FINE_LOCATION),
                REQUEST_LOCATION_PERMISSION
            )
        }
    }

    override fun onRequestPermissionsResult(
        requestCode: Int,
        permissions: Array<out String>,
        grantResults: IntArray
    ) {
        super.onRequestPermissionsResult(requestCode, permissions, grantResults)
        if (requestCode == REQUEST_LOCATION_PERMISSION) {
            if (grantResults.isNotEmpty() && grantResults[0] == PackageManager.PERMISSION_GRANTED) {
                // Permissão concedida — inicializar localização aqui
            }
        }
    }
}
```

> **📸 Print 7 — Obrigatório:** Captura do app rodando no emulador ou dispositivo exibindo o **diálogo de solicitação de permissão de localização** ("Allow DroidMap to access this device's location?").

---

## 7. Configurando o MapView no layout XML

Abra o arquivo de layout `res > layout > activity_main.xml` e substitua o conteúdo pelo seguinte:

```xml
<?xml version="1.0" encoding="utf-8"?>
<androidx.constraintlayout.widget.ConstraintLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    xmlns:app="http://schemas.android.com/apk/res-auto"
    android:layout_width="match_parent"
    android:layout_height="match_parent">

    <org.osmdroid.views.MapView
        android:id="@+id/mapView"
        android:layout_width="0dp"
        android:layout_height="0dp"
        app:layout_constraintTop_toTopOf="parent"
        app:layout_constraintBottom_toBottomOf="parent"
        app:layout_constraintStart_toStartOf="parent"
        app:layout_constraintEnd_toEndOf="parent" />

</androidx.constraintlayout.widget.ConstraintLayout>
```

> **📸 Print 8 — Obrigatório:** Captura do arquivo `activity_main.xml` aberto no editor em modo **Split** (código + preview lado a lado), com o componente `MapView` visível no XML e ocupando toda a tela no preview.

---

## 8. Inicializando o mapa no Activity

Agora vamos configurar o mapa dentro do `MainActivity.kt`. Atualize o arquivo completo:

```kotlin
package com.example.droidmap

import android.Manifest
import android.content.pm.PackageManager
import android.os.Bundle
import androidx.appcompat.app.AppCompatActivity
import androidx.core.app.ActivityCompat
import androidx.core.content.ContextCompat
import org.osmdroid.config.Configuration
import org.osmdroid.tileprovider.tilesource.TileSourceFactory
import org.osmdroid.util.GeoPoint
import org.osmdroid.views.MapView

class MainActivity : AppCompatActivity() {

    private lateinit var mapView: MapView

    companion object {
        private const val REQUEST_LOCATION_PERMISSION = 1001
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Configuração obrigatória do OSMDroid (antes de setContentView)
        Configuration.getInstance().load(this, getPreferences(MODE_PRIVATE))

        setContentView(R.layout.activity_main)

        mapView = findViewById(R.id.mapView)
        inicializarMapa()
        solicitarPermissaoLocalizacao()
    }

    private fun inicializarMapa() {
        mapView.setTileSource(TileSourceFactory.MAPNIK)  // Tiles do OpenStreetMap
        mapView.setMultiTouchControls(true)               // Habilita zoom por pinça
        mapView.controller.setZoom(15.0)                  // Nível de zoom inicial

        // Centraliza o mapa em São Paulo como ponto inicial
        val saoPaulo = GeoPoint(-23.5505, -46.6333)
        mapView.controller.setCenter(saoPaulo)
    }

    // Ciclo de vida: pausar e retomar o mapa corretamente
    override fun onResume() {
        super.onResume()
        mapView.onResume()
    }

    override fun onPause() {
        super.onPause()
        mapView.onPause()
    }

    private fun solicitarPermissaoLocalizacao() {
        if (ContextCompat.checkSelfPermission(
                this, Manifest.permission.ACCESS_FINE_LOCATION
            ) != PackageManager.PERMISSION_GRANTED
        ) {
            ActivityCompat.requestPermissions(
                this,
                arrayOf(Manifest.permission.ACCESS_FINE_LOCATION),
                REQUEST_LOCATION_PERMISSION
            )
        }
    }
}
```

> **📸 Print 9 — Obrigatório:** Captura do app rodando no emulador com o **mapa do OpenStreetMap carregado e visível**, centralizado em São Paulo. Os tiles do mapa devem estar carregados (não telas cinzas em branco).

---

## 9. Exibindo a localização GPS do usuário

O OSMDroid oferece a classe `MyLocationNewOverlay` para exibir e seguir a posição do usuário no mapa automaticamente.

Adicione o seguinte método ao `MainActivity.kt` e chame-o dentro de `inicializarMapa()`:

```kotlin
import org.osmdroid.views.overlay.mylocation.GpsMyLocationProvider
import org.osmdroid.views.overlay.mylocation.MyLocationNewOverlay

private fun adicionarOverlayLocalizacao() {
    val locationOverlay = MyLocationNewOverlay(
        GpsMyLocationProvider(this),
        mapView
    )
    locationOverlay.enableMyLocation()       // Exibe o ícone de localização
    locationOverlay.enableFollowLocation()   // Mapa segue o usuário

    mapView.overlays.add(locationOverlay)
    mapView.invalidate()
}
```

Chame `adicionarOverlayLocalizacao()` dentro de `inicializarMapa()`:

```kotlin
private fun inicializarMapa() {
    mapView.setTileSource(TileSourceFactory.MAPNIK)
    mapView.setMultiTouchControls(true)
    mapView.controller.setZoom(15.0)
    adicionarOverlayLocalizacao() // <- adicionar aqui
}
```

> **📸 Print 10 — Obrigatório:** Captura do emulador com a **localização simulada ativada** (usando "Extended Controls > Location" no AVD) e o **ícone de posição do usuário visível no mapa**.

---

## 10. Adicionando um marcador (Marker)

Marcadores são pins que identificam pontos de interesse no mapa. Adicione o método abaixo ao `MainActivity.kt`:

```kotlin
import org.osmdroid.views.overlay.Marker

private fun adicionarMarcador(lat: Double, lon: Double, titulo: String, descricao: String) {
    val marker = Marker(mapView)
    marker.position = GeoPoint(lat, lon)
    marker.setAnchor(Marker.ANCHOR_CENTER, Marker.ANCHOR_BOTTOM)
    marker.title = titulo
    marker.snippet = descricao

    mapView.overlays.add(marker)
    mapView.invalidate()
}
```

Chame o método dentro de `onCreate()` para adicionar um pin de exemplo:

```kotlin
adicionarMarcador(
    lat = -23.5617,
    lon = -46.6560,
    titulo = "Avenida Paulista",
    descricao = "Principal avenida de São Paulo"
)
```

> **📸 Print 11 — Obrigatório:** Captura do app com o **marcador (pin) visível no mapa** sobre a Avenida Paulista ou o ponto de sua escolha.

---

## 11. Adicionando múltiplos marcadores com lista

Para gerenciar vários pontos de interesse, utilize uma `data class` e uma lista.

Crie o arquivo `app > src > main > java > com > example > droidmap > model > Ponto.kt`:

```kotlin
package com.example.droidmap.model

data class Ponto(
    val nome: String,
    val descricao: String,
    val latitude: Double,
    val longitude: Double
)
```

No `MainActivity.kt`, adicione o método que popula os marcadores a partir da lista:

```kotlin
import com.example.droidmap.model.Ponto

private fun adicionarMultiplosMarcadores() {
    val pontos = listOf(
        Ponto("Avenida Paulista", "Principal avenida de SP", -23.5617, -46.6560),
        Ponto("Parque Ibirapuera", "Maior parque de São Paulo", -23.5874, -46.6576),
        Ponto("Museu do Ipiranga", "Museu histórico nacional", -23.5867, -46.6101),
        Ponto("Pinacoteca do Estado", "Museu de artes visuais", -23.5344, -46.6342),
        Ponto("Mercadão de SP", "Mercado Municipal de São Paulo", -23.5418, -46.6290)
    )

    pontos.forEach { ponto ->
        adicionarMarcador(
            lat = ponto.latitude,
            lon = ponto.longitude,
            titulo = ponto.nome,
            descricao = ponto.descricao
        )
    }

    // Centraliza o mapa para mostrar todos os pontos
    mapView.controller.setZoom(13.0)
    mapView.controller.setCenter(GeoPoint(-23.5617, -46.6560))
}
```

Substitua a chamada anterior por `adicionarMultiplosMarcadores()` no `onCreate()`.

> **📸 Print 12 — Obrigatório:** Captura do app com **5 ou mais marcadores visíveis simultaneamente no mapa**, com zoom suficiente para mostrar todos os pins na mesma tela.

---

## 12. Busca de endereços com Geocoder

O Android possui a classe `Geocoder` nativa que converte um texto de endereço em coordenadas geográficas (latitude e longitude), sem necessidade de API externa.

Adicione uma `SearchView` ou `EditText` no layout `activity_main.xml`:

```xml
<EditText
    android:id="@+id/etBusca"
    android:layout_width="0dp"
    android:layout_height="wrap_content"
    android:hint="Buscar endereço..."
    android:padding="12dp"
    android:background="@android:color/white"
    android:imeOptions="actionSearch"
    android:inputType="text"
    app:layout_constraintTop_toTopOf="parent"
    app:layout_constraintStart_toStartOf="parent"
    app:layout_constraintEnd_toEndOf="parent"
    android:margin="12dp"/>
```

No `MainActivity.kt`, implemente a busca:

```kotlin
import android.location.Geocoder
import android.view.KeyEvent
import android.widget.EditText
import java.util.Locale

private fun configurarBusca() {
    val etBusca = findViewById<EditText>(R.id.etBusca)

    etBusca.setOnKeyListener { _, keyCode, event ->
        if (keyCode == KeyEvent.KEYCODE_ENTER &&
            event.action == KeyEvent.ACTION_DOWN) {
            buscarEndereco(etBusca.text.toString())
            true
        } else false
    }
}

private fun buscarEndereco(endereco: String) {
    val geocoder = Geocoder(this, Locale("pt", "BR"))

    @Suppress("DEPRECATION")
    val resultados = geocoder.getFromLocationName(endereco, 1)

    if (!resultados.isNullOrEmpty()) {
        val resultado = resultados[0]
        val ponto = GeoPoint(resultado.latitude, resultado.longitude)

        // Navega o mapa para o endereço encontrado
        mapView.controller.animateTo(ponto)
        mapView.controller.setZoom(16.0)

        // Adiciona um marcador no resultado
        adicionarMarcador(
            lat = resultado.latitude,
            lon = resultado.longitude,
            titulo = endereco,
            descricao = resultado.getAddressLine(0) ?: ""
        )
    }
}
```

Chame `configurarBusca()` no `onCreate()`.

> **📸 Print 13 — Obrigatório:** Captura do app com o **campo de busca visível no topo da tela**, um endereço digitado e o **mapa navegando para o resultado** com um marcador posicionado no local encontrado.

---

## 13. InfoWindow ao tocar em um marcador

O OSMDroid exibe automaticamente um balão de informação (InfoWindow) quando o usuário toca em um marcador que possui `title` e `snippet` definidos. O comportamento padrão já está ativo desde o Passo 10.

Para personalizar a aparência do balão, crie um layout customizado `res > layout > info_window.xml`:

```xml
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout
    xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="200dp"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:background="@android:color/white"
    android:padding="12dp"
    android:elevation="8dp">

    <TextView
        android:id="@+id/tvTitulo"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textStyle="bold"
        android:textSize="14sp"
        android:textColor="#212121"/>

    <TextView
        android:id="@+id/tvDescricao"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:textSize="12sp"
        android:textColor="#757575"
        android:layout_marginTop="4dp"/>

</LinearLayout>
```

> **📸 Print 14 — Obrigatório:** Captura do app com um **marcador tocado e o balão de InfoWindow aberto** sobre ele, exibindo o título e a descrição do ponto.

---

## 14. Desenhando uma rota com Polyline

Uma `Polyline` é uma linha que conecta uma sequência de pontos geográficos no mapa, simulando uma rota entre locais.

Adicione o método ao `MainActivity.kt`:

```kotlin
import android.graphics.Color
import org.osmdroid.views.overlay.Polyline

private fun desenharRota() {
    val pontoInicio = GeoPoint(-23.5617, -46.6560)  // Av. Paulista
    val pontoFim    = GeoPoint(-23.5874, -46.6576)  // Parque Ibirapuera

    val polyline = Polyline()
    polyline.setPoints(
        listOf(
            pontoInicio,
            GeoPoint(-23.5700, -46.6560),  // ponto intermediário
            GeoPoint(-23.5800, -46.6570),  // ponto intermediário
            pontoFim
        )
    )
    polyline.color = Color.parseColor("#1565C0")  // Azul escuro
    polyline.width = 8f

    mapView.overlays.add(polyline)

    // Adiciona marcadores de início e fim
    adicionarMarcador(-23.5617, -46.6560, "Início", "Avenida Paulista")
    adicionarMarcador(-23.5874, -46.6576, "Destino", "Parque Ibirapuera")

    // Ajusta o zoom para mostrar toda a rota
    mapView.controller.setZoom(14.0)
    mapView.controller.setCenter(GeoPoint(-23.5745, -46.6568))
    mapView.invalidate()
}
```

Chame `desenharRota()` no `onCreate()`.

> **📸 Print 15 — Obrigatório:** Captura do app com a **linha de rota azul desenhada no mapa** conectando os dois marcadores (início e destino).

---

## 15. Testando o aplicativo

### Testando no emulador (AVD)

1. No Android Studio, clique em **Device Manager** (ícone de celular na barra lateral direita)
2. Crie um AVD com API 24 ou superior (recomendado: Pixel 6, API 34)
3. Inicie o emulador
4. Para simular localização GPS: clique nos **três pontinhos** do emulador → **Location** → insira latitude e longitude manualmente e clique em **Send**

### Testando em dispositivo físico

1. Ative o **Modo Desenvolvedor** no dispositivo (Configurações > Sobre o telefone > toque 7x em "Número da versão")
2. Ative a opção **Depuração USB** (Configurações > Opções do desenvolvedor)
3. Conecte o dispositivo via USB
4. No Android Studio, selecione o dispositivo na barra superior e clique em **Run**

> **📸 Print 16 — Obrigatório:** Captura do app rodando no **emulador ou dispositivo físico** com o mapa carregado, marcadores visíveis e a localização GPS ativa simultaneamente.

> **📸 Print 17 — Sugerido:** Captura das **ferramentas de localização do emulador** (Extended Controls > Location) com coordenadas preenchidas, mostrando a simulação de GPS.

---

## 16. Considerações finais

Este tutorial demonstrou o desenvolvimento completo de um aplicativo Android de mapas interativos utilizando **Kotlin** e **OSMDroid**, cobrindo as seguintes funcionalidades:

- Configuração do ambiente e dependências
- Integração com o OpenStreetMap via OSMDroid
- Exibição da localização GPS do usuário em tempo real
- Gerenciamento de múltiplos marcadores com `data class`
- Busca de endereços com `Geocoder` nativo do Android
- Exibição de InfoWindow customizada
- Desenho de rotas com `Polyline`

### Possíveis evoluções do projeto

- Integração com a **OSRM API** para cálculo de rotas reais com curvas e ruas
- Suporte a **tiles offline** para uso sem conexão
- Filtro de marcadores por categoria
- Persistência dos pontos favoritos com **Room Database**
- Interface com **Material Design 3**

### Referências

- [Documentação oficial do OSMDroid](https://github.com/osmdroid/osmdroid/wiki)
- [OpenStreetMap](https://www.openstreetmap.org/)
- [Android Developers — Localização](https://developer.android.com/training/location)
- [Geocoder — Android Developers](https://developer.android.com/reference/android/location/Geocoder)

---

*Desenvolvido por [Felipe Shimizu](https://www.devfelipeshimizu.me/) — [GitHub](https://github.com/Felipe-SMZ) · [LinkedIn](https://linkedin.com/in/felipesshimizu)*