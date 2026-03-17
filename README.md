# 🗺️ DroidMap

> App Android de mapas interativos com OpenStreetMap, GPS em tempo real, busca de endereços e rotas — desenvolvido em Kotlin como projeto didático e de portfólio.

![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![OSMDroid](https://img.shields.io/badge/OSMDroid-6.1.18-blue?style=for-the-badge)
![Min SDK](https://img.shields.io/badge/Min%20SDK-API%2024-orange?style=for-the-badge)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

---

## 📱 Sobre o projeto

**DroidMap** é um aplicativo Android desenvolvido inteiramente em **Kotlin** que demonstra o uso completo da biblioteca **OSMDroid** (OpenStreetMap) para criação de mapas interativos. O projeto foi construído como material didático — com tutorial passo a passo — e também serve como projeto de portfólio demonstrando boas práticas de desenvolvimento Android.

O app utiliza apenas ferramentas **open source**, sem necessidade de API key paga (como o Google Maps exige).

---

## ✨ Funcionalidades

- 📍 **Localização em tempo real** via GPS do dispositivo
- 📌 **Múltiplos marcadores** com título e descrição em cada ponto
- 🔍 **Busca de endereços** com Geocoding nativo do Android
- 🗺️ **Rota entre pontos** desenhada com Polyline no mapa
- 💬 **InfoWindow** ao tocar em um marcador
- 🖐️ Gestos de **zoom e pan** com suporte a multitouch
- 🌐 Tiles do mapa carregados via **OpenStreetMap (MAPNIK)**

---

## 🛠️ Tecnologias utilizadas

| Tecnologia | Versão | Uso |
|---|---|---|
| Kotlin | 1.9+ | Linguagem principal |
| Android SDK | API 24+ | Plataforma |
| OSMDroid | 6.1.18 | Renderização do mapa |
| Android Geocoder | nativo | Busca de endereços |
| ViewBinding | - | Acesso às views |

---

## 🚀 Como rodar o projeto

### Pré-requisitos

- Android Studio Hedgehog (2023.1.1) ou superior
- JDK 17
- Dispositivo ou emulador com Android API 24+
- Conexão com a internet (para carregar os tiles do mapa)

### Passo a passo

```bash
# 1. Clone o repositório
git clone https://github.com/Felipe-SMZ/DroidMap.git

# 2. Abra no Android Studio
# File > Open > selecione a pasta DroidMap

# 3. Aguarde o Gradle sincronizar

# 4. Rode o projeto
# Run > Run 'app' (Shift + F10)
```

> ⚠️ **Permissões necessárias:** O app solicitará permissão de localização na primeira execução. Aceite para habilitar o GPS.

---

## 📂 Estrutura do projeto

```
DroidMap/
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/com/example/droidmap/
│   │       │   ├── MainActivity.kt          # Activity principal com o mapa
│   │       │   ├── model/
│   │       │   │   └── Ponto.kt             # Data class para marcadores
│   │       │   └── util/
│   │       │       └── MapUtils.kt          # Funções auxiliares do mapa
│   │       ├── res/
│   │       │   ├── layout/
│   │       │   │   └── activity_main.xml    # Layout com MapView
│   │       │   └── values/
│   │       │       └── strings.xml
│   │       └── AndroidManifest.xml
│   └── build.gradle
└── README.md
```

---

## 📖 Tutorial completo

Este projeto acompanha um **tutorial detalhado** com prints de cada etapa, cobrindo:

1. Criação do projeto no Android Studio
2. Configuração do OSMDroid via Gradle
3. Permissões no `AndroidManifest.xml`
4. Permissão de localização em runtime
5. Configuração do `MapView` no XML
6. Inicialização do mapa no `Activity`
7. Centralização no GPS do usuário
8. Adição de marcadores individuais
9. Lista de múltiplos marcadores
10. Busca de endereços com Geocoder
11. InfoWindow personalizada
12. Rota com Polyline entre pontos

> 📄 O tutorial completo está disponível em [`/docs/tutorial.pdf`](./docs/tutorial.pdf)

---

## 🤝 Contribuindo

Contribuições são bem-vindas! Siga os passos:

```bash
# 1. Faça um fork do projeto
# 2. Crie uma branch para sua feature
git checkout -b feature/minha-feature

# 3. Commit suas mudanças
git commit -m "feat: adiciona minha feature"

# 4. Push para a branch
git push origin feature/minha-feature

# 5. Abra um Pull Request
```

---

## 📄 Licença

Este projeto está sob a licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

---

## 👨‍💻 Autor

Feito com ❤️ e Kotlin por **Felipe Shimizu**.

[![Portfólio](https://img.shields.io/badge/Portf%C3%B3lio-devfelipeshimizu.me-FF5722?style=flat-square&logo=google-chrome&logoColor=white)](https://www.devfelipeshimizu.me/)
[![GitHub](https://img.shields.io/badge/GitHub-Felipe--SMZ-181717?style=flat-square&logo=github)](https://github.com/Felipe-SMZ)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-felipesshimizu-0A66C2?style=flat-square&logo=linkedin)](https://linkedin.com/in/felipesshimizu)
