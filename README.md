---

# 🐉 Museu da Saga Buu

Projeto de página web interativa inspirada na **Saga Majin Buu de Dragon Ball Z**.
O site apresenta personagens, mangás e cenas marcantes da saga através de **animações, efeitos visuais e easter eggs interativos**.

---

# 📖 Sobre o Projeto

O **Museu da Saga Buu** é uma experiência visual onde o usuário navega por diferentes seções da saga com efeitos cinematográficos.

O site utiliza:

* animações ao rolar a página
* telas com background temático
* vídeos secretos ativados por áreas clicáveis
* menu hamburguer de navegação
* efeitos visuais (flash, tremor, filtros)

A ideia é simular um **museu digital da Saga Buu**, revelando momentos importantes da história.

---

# 🧰 Tecnologias Utilizadas

* **HTML5**
* **CSS3**
* **JavaScript (Vanilla JS)**

Principais recursos utilizados:

* `scroll animations`
* `position fixed`
* `CSS animations`
* `event listeners`
* `DOM manipulation`

---

# 📂 Estrutura do Projeto

```
/projeto
│
├── index.html
├── style.css
├── script.js
│
├── img/
│   ├── background.png
│   ├── gohan.png
│   ├── vegito.png
│   ├── vegeta.png
│   ├── superbuu.jpg
│   └── mangas...
│
├── video/
│   ├── sacrificio.mp4
│   ├── gohan.mp4
│   ├── vegito.mp4
│   └── superbuu.mp4
│
└── README.md
```

---

# 🎬 Funcionalidades

## Tela Inicial

* Um **GIF do Goku usando Kamehameha** aparece ao iniciar o site.
* Após alguns segundos, a tela desaparece revelando o conteúdo.

---

## Menu Hamburguer

Menu fixo no canto superior direito contendo links para:

* Início
* Mangás
* Gohan
* Vegito
* Vegeta

---

## Seção Mangás

Mostra capas de mangás relacionadas à saga.

Efeitos:

* aparecem com **animação ao rolar a página**
* fundo temático com overlay escuro

---

## Personagens

### Gohan Místico

Frase icônica:

> "Lutar com você? Não, eu vou matar você."

Possui um **trigger invisível** que abre um vídeo da cena.

---

### Vegito

Mostra o guerreiro resultante da **fusão Potara entre Goku e Vegeta**.

Também possui **trigger secreto para vídeo**.

---

### Vegeta

Seção dedicada ao momento marcante de redenção do personagem.

---

# 🥚 Easter Eggs

O site possui **áreas invisíveis clicáveis** que ativam vídeos:

| Personagem     | Ação                         |
| -------------- | ---------------------------- |
| Olho escondido | abre vídeo do sacrifício     |
| Gohan          | abre cena do personagem      |
| Vegito         | abre cena da fusão           |
| Super Buu      | ativa efeito maligno + vídeo |

---

# ✨ Efeitos Visuais

O projeto utiliza diversos efeitos:

* ⚡ Flash de energia ao abrir vídeos
* 🫨 Tremor quando o **Buu maligno** é ativado
* 🌑 Overlay escuro em backgrounds
* 🎞 transições suaves entre seções
* 📜 animações ao rolar a página

---

# ▶️ Como Executar

1. Baixe o projeto
2. Extraia os arquivos
3. Abra o arquivo:

```
index.html
```

em qualquer navegador moderno.

---

# 📸 Demonstração

Fluxo do site:

```
GIF inicial
   ↓
Tela principal
   ↓
Mangás
   ↓
Gohan
   ↓
Vegito
   ↓
Vegeta
```

---

# 🎯 Objetivo do Projeto

Este projeto foi desenvolvido para praticar:

* manipulação do DOM
* animações em CSS
* eventos de scroll
* interatividade com JavaScript
* criação de experiências imersivas em páginas web
