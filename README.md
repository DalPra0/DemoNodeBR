# DemoNodeBR — JavaScript além do Node.js

![Swift](https://img.shields.io/badge/Swift-F05138?style=for-the-badge&logo=swift&logoColor=white)
![SwiftUI](https://img.shields.io/badge/SwiftUI-0A84FF?style=for-the-badge&logo=swift&logoColor=white)
![iOS](https://img.shields.io/badge/iOS_26.1%2B-000000?style=for-the-badge&logo=apple&logoColor=white)
![WebKit](https://img.shields.io/badge/WebKit-006CFF?style=for-the-badge&logo=safari&logoColor=white)
![License](https://img.shields.io/github/license/DalPra0/DemoNodeBR?style=for-the-badge)

App de demonstração da palestra no First NodeBR Curitiba (2025): como usar bibliotecas JavaScript dentro de um app Swift nativo, com `WKWebView`. O mesmo padrão sustenta o dado 3D do [Dice & Dragons](https://github.com/DalPra0/Nano04DnDice), publicado na App Store.

## A ideia
O app é nativo (SwiftUI). Cada demo é uma página HTML pequena, guardada como texto em um arquivo Swift, que carrega uma biblioteca JavaScript e roda dentro de um `WKWebView`. O Swift e a página conversam nos dois sentidos, e é isso que a palestra mostra.

```text
SwiftUI (lista de bibliotecas)
   └── LibraryDemoView ── JSWebView (UIViewRepresentable → WKWebView)
                              ├── Swift → JS : evaluateJavaScript("handleSwiftMessage(...)")
                              └── JS → Swift : window.webkit.messageHandlers.swiftHandler.postMessage(...)
```

## Demos

| Biblioteca | Versão | O que a demo faz |
|---|---|---|
| [Chart.js](https://www.chartjs.org) | 4.4.0 | Gráficos animados; troca entre barras, linhas e rosca; dados de vendas de 2024 |
| [TensorFlow.js](https://www.tensorflow.org/js) | 4.11.0 | Machine learning no navegador; preditor de preço de casas por área e quartos, treinado na hora |
| [Tone.js](https://tonejs.github.io) | 14.8.49 | Mini sintetizador de 8 notas, com forma de onda, volume e sequenciador automático |
| [D3.js](https://d3js.org) | 7 | Rede de tecnologias com física: arraste os nós e adicione novos |
| [Particles.js](https://vincentgarreau.com/particles.js/) | 2.0.0 | Partículas com 4 presets (neve, nasa, bolhas, confete) e controles de quantidade, velocidade e formato |
| [Lottie](https://airbnb.io/lottie/) (bodymovin) | 5.12.2 | Player de animações vetoriais com play, pause, stop e velocidade |
| [QRCode.js](https://davidshimjs.github.io/qrcodejs/) | 1.0.0 | Gerador de QR code com 3 tamanhos e presets de WhatsApp, e-mail, Wi-Fi e URL |

## Como o código está organizado

```text
DemoNodeBR/
  Models/JSLibrary.swift            enum com as 7 bibliotecas (nome, descrição, ícone)
  ViewModels/                       lista de bibliotecas; LibraryDemoViewModel escolhe o HTML da demo
  Views/JSWebView.swift             a ponte WKWebView ↔ SwiftUI
  Views/LibraryDemoView.swift       tela de cada demo
  Demos/*.swift                     o HTML de cada biblioteca
```

- `JSWebView` ativa JavaScript, registra o handler `swiftHandler` e carrega o HTML com `loadHTMLString`. A página define `handleSwiftMessage`, e os botões nativos do SwiftUI (como "Linha" e "Barra" no Chart.js ou "Tocar Sequência" no Tone.js) a chamam para controlar a demo.
- Sem dependências de terceiros no Xcode: as bibliotecas JavaScript vêm de CDN (jsDelivr, cdnjs e o site do D3).

## Rodar

1. Abra `DemoNodeBR.xcodeproj` no Xcode (alvo iOS 26.1, iPhone e iPad).
2. Rode em um simulador. **Precisa de internet**: as bibliotecas e a animação do Lottie são baixadas no momento.
3. A página aceita inspeção: com o app aberto no simulador, use *Develop → Simulator* no Safari.

## Limites (é uma demo)
- Depende de CDN; sem internet as demos não carregam. Em um app de produção, vale empacotar os arquivos `.js` no app.
- O handler `swiftHandler` só registra a mensagem no console; o caminho JS → Swift está montado, mas não aciona nada no app.
- `handleSwiftMessage('\(message)')` monta o JavaScript por interpolação de texto, sem escapar aspas. Serve para a demo; com entrada de usuário real, serialize como JSON.

## Autor
Lucas Dal Pra Brascher · [dalpra0.dev](https://dalpra0.dev) · [LinkedIn](https://www.linkedin.com/in/lucas-dal-pra-2115692b6/)

## Licença
MIT. Veja [LICENSE](LICENSE).
