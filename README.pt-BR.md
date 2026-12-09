# 🟣 Twitch Legacy

🌐 **Idioma / Language:** **🇧🇷 Português (BR)** | [🇺🇸 English](README.md)

![Projeto BR](https://img.shields.io/badge/Projeto-100%25%20BR%20%F0%9F%87%A7%F0%9F%87%B7-009c3b.svg)
![Plataforma](https://img.shields.io/badge/iOS-9.0%2B-blue.svg)
![Linguagem](https://img.shields.io/badge/Linguagem-Objective--C-orange.svg)
![Arquitetura](https://img.shields.io/badge/Arch-arm64%20%7C%20armv7-lightgrey.svg)

Cliente leve, rápido e com visual renovado para assistir transmissões da Twitch em dispositivos Apple clássicos rodando **iOS 9.0 ou superior**. Um projeto **100% brasileiro** feito para dar sobrevida a iPhones e iPads antigos sem abrir mão de uma interface moderna e funcional.

---

## 🇧🇷 Sobre o Projeto

Com o fim do suporte oficial do aplicativo da Twitch para versões mais antigas do iOS, diversos dispositivos perfeitamente funcionais ficaram sem acesso prático às lives. O **Twitch Legacy** resolve esse problema trazendo uma experiência nativa otimizada para hardwares legados, combinando baixo consumo de memória com um layout atual que destaca os canais ao vivo.

---

## ✨ Destaques e Recursos

- **Interface Moderna e Chamativa:** Tema escuro com cards estilizados, cantos arredondados, destaque visual em neon e selo animado de **AO VIVO** para facilitar a visualização das transmissões ativas.
- **Feedback Tátil e Visual:** Animações suaves de escala e brilho ao tocar nos cards das lives, deixando a navegação muito mais fluida.
- **Compatibilidade Ampla (`armv7` e `arm64`):** Roda nativamente a partir do **iOS 9.0**, atendendo tanto aparelhos 32-bit (como iPad 2, iPad 3, iPad mini 1 e iPhone 4s/5) quanto 64-bit (iPhone 5s+, iPad Air+, etc.).
- **Leveza Nativa:** Construído diretamente sobre **Objective-C**, **UIKit** e **QuartzCore**, garantindo carregamento ágil e estabilidade mesmo em dispositivos com pouca memória RAM.

---

## 📸 Capturas de Tela

| Tela Inicial | Lista de Lives | Player ao Vivo |
| :---: | :---: | :---: |
| ![Tela Inicial](screenshots/home.png) | ![Lista de Lives](screenshots/lives.png) | ![Player](screenshots/player.png) |

---

## 📋 Requisitos

- **Sistema Operacional:** iOS 9.0 ou superior (iPhone e iPad)
- **Arquiteturas suportadas:** `armv7` (32-bit) e `arm64` (64-bit)
- **Método de Instalação:** Sideloadly, AltStore ou dispositivo com Jailbreak (`AppSync Unified`)

---

## 🚀 Como Instalar (`.ipa`)

### Via Sideloadly (Windows / macOS)
1. Baixe o arquivo `.ipa` mais recente na aba **[Releases](https://github.com/LuisArDev/twitch-legacy/releases)** deste repositório.
2. Abra o **Sideloadly** e conecte seu iPhone ou iPad ao computador via cabo USB.
3. Arraste o arquivo `.ipa` para o programa, informe seu Apple ID e clique em **Start**.
4. No dispositivo, vá em **Ajustes > Geral > Gerenciamento de Dispositivos** (ou *Perfis*) e confie no certificado instalado.

### Via Jailbreak
1. Certifique-se de ter o tweak **AppSync Unified** instalado pelo Cydia.
2. Transfira o `.ipa` para o aparelho e instale diretamente pelo **Filza File Manager**.

---

## 🛠️ Tecnologias Utilizadas

- **Linguagem:** Objective-C
- **Frameworks Nativos:** `UIKit`, `Foundation`, `QuartzCore`
- **Interface & Animações:** `NSLayoutAnchor`, `UIStackView`, `CABasicAnimation`

---

## 👨‍💻 Autor

Desenvolvido no Brasil por **[Luis Arthur (LuisArDev)](https://github.com/LuisArDev)**.
