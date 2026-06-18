# 🎬 Netflix Clone UI

Aplicativo Android nativo desenvolvido em *Kotlin* que recria a tela principal da Netflix. O projeto foi construído de forma 100% nativa **para fins de estudo e aprendizado**, dispensando o uso de bibliotecas de terceiros para compreender a fundo os processos de rede e carregamento de imagens que as ferramentas de mercado abstraem no dia a dia.
---

## 💡 Funcionalidades

* *Integração de API Nativa:*
    * Requisições HTTP e *parsing* de JSON estruturados do zero usando `HttpsURLConnection` e `JSONObject`.
    * Arquitetura de consumo de dados desenvolvida sem o uso de frameworks para consolidar o entendimento do fluxo de dados.
* *Carregamento de Imagens Customizado:*
    * Download assíncrono e conversão direta do fluxo de rede para `Bitmap` nativo via `BitmapFactory`.
    * Substitui a dependência de bibliotecas famosas de cache e imagem, como Glide ou Picasso.
* *Design e Interface (Nested RecyclerViews):*
    * Estruturação visual focada na experiência do usuário da Netflix.
    * Utilização de listas aninhadas (*Nested RecyclerViews*): uma lista vertical principal que gerencia múltiplas listas horizontais dinâmicas para o catálogo de filmes.

---

## ⬇️ Baixe para Testar!

Você pode baixar o arquivo APK diretamente e instalar no seu celular para testar.

* *Arquivo APK:* [app-debug.apk](https://github.com/fernandes-gustavo/app-netflix-remake/releases/download/v1.0/app-debug.apk)
* *Instruções de Instalação:* Lembre-se de permitir a instalação de aplicativos de "fontes desconhecidas" nas configurações do seu celular.
