# 🎤 Zingan — Landing Page

> "Quem canta seus males espanta" — Landing page de um app fictício de karaokê com IA, desenvolvida como projeto prático da Formação Full-Stack da Rocketseat.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![Status](https://img.shields.io/badge/status-conclu%C3%ADdo-brightgreen?style=for-the-badge)

## 📸 Preview

<img
            src="assets/printscreen-home.png
            alt="Landpage"
          />

## 📖 Sobre o projeto

O **Zingan** é o produto fictício de um desafio prático de front-end: uma landing page completa para um app de karaokê que usa IA para remover a voz original das músicas e avaliar a afinação de quem canta. O objetivo do projeto foi treinar a construção de uma página 100% responsiva a partir de um layout de referência, com HTML semântico, boas práticas de acessibilidade e uma arquitetura de CSS organizada por seção.

## ✨ O que a página apresenta

- **Header** fixo com navegação (Conheça o app, Funcionalidades, Planos e preços) e CTA de download
- **Hero** com waveform ilustrativo e chamadas para ação (Ver planos / Baixar agora)
- **Seção "Conheça o app"** explicando o diferencial de IA do produto
- **Cards de funcionalidades**: biblioteca de músicas, experiência gamificada e gravação de performances
- **Planos e preços**: comparação entre os planos Básico, Premium e Família
- **CTA final de download** com badges de App Store e Google Play
- **Footer completo** com links institucionais, legais e redes sociais

## 🛠️ Tecnologias utilizadas

- **HTML5** semântico
- **CSS3** com Flexbox e Grid para o layout
- Classes utilitárias próprias (`container`, `grid`, `flex`, `gap-*`) para composição rápida
- Atributos de acessibilidade (`aria-label` em links de ícones, por exemplo)
- Design 100% responsivo

## 📁 Estrutura do projeto

```
zingan/
├── assets/
│   ├── icons/
│   ├── bg-hero-desktop.svg
│   ├── logo.svg
│   ├── music-bars.svg
│   ├── illustration.svg
│   └── ... (imagens e mockups de tela)
├── styles/
│   ├── global.css
│   ├── header.css
│   ├── hero.css
│   ├── features.css
│   ├── cards.css
│   ├── about.css
│   ├── pricing.css
│   ├── download.css
│   ├── sections.css
│   ├── social.css
│   ├── buttons.css
│   ├── footer.css
│   └── utility.css
└── index.html
```

O CSS foi dividido em um arquivo por seção da página, o que facilita a manutenção e deixa claro onde mexer quando algo precisa mudar.

## 💻 Como rodar localmente

```bash
# Clone o repositório
git clone <https://github.com/rodrigobaiaodev/zingan>

# Entre na pasta do projeto
cd zingan

# Abra o index.html no navegador
# ou, se tiver a extensão Live Server no VS Code:
# clique com o botão direito em index.html > "Open with Live Server"
```

Não há dependências ou build step — é HTML e CSS puros.

## 🎯 Aprendizados

Este projeto reforçou:
- Tradução fiel de um layout de design para código
- Organização de CSS em múltiplos arquivos sem perder consistência visual
- Boas práticas de HTML semântico e acessibilidade básica
- Construção de páginas responsivas com Flexbox e Grid

## 👨‍💻 Autor

**Rodrigo Baião**

- GitHub: [@rodrigobaiaodev](https://github.com/rodrigobaiaodev)
- LinkedIn: [linkedin.com/in/rodrigo-baiao](https://linkedin.com/in/rodrigo-baiao)
- E-mail: rodrigobaiao.dev@gmail.com

## 📄 Licença

Este projeto foi desenvolvido para fins de estudo. Sinta-se à vontade para usá-lo como referência.