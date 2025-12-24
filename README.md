# 🚦 Sinaleiro & Eventos DOM

> Projeto de estudo focado na interação entre **JavaScript** e elementos HTML (**DOM**).

Este projeto é um laboratório de testes para eventos de mouse e controle de estado. Ele simula um semáforo funcional e uma área interativa que reage a diferentes ações do usuário (clique, passar o mouse, retirar o mouse).

## 🚀 Tecnologias Utilizadas

- **HTML5** (Estrutura)
- **CSS3** (Estilização interna)
- **JavaScript** (Lógica de estado e manipulação de estilos)

## ⚙️ Funcionalidades

- [x] **Semáforo Funcional:** Um botão que alterna as cores e textos ciclicamente (Verde -> Amarelo -> Vermelho -> Verde).
- [x] **Controle de Estado:** Uso de variáveis de controle (`estado = 0, 1, 2`) para gerenciar a lógica do semáforo.
- [x] **Eventos de Mouse (Mouse Events):**
    - `mouseenter`: Detecta quando o cursor entra na área.
    - `mouseout`: Detecta quando o cursor sai da área.
    - `click`: Detecta o clique do usuário.
- [x] **Manipulação de Estilos:** Alteração dinâmica de `background-color` e `innerText` via JavaScript.

## 🧠 Aprendizados e Destaques do Código

Neste projeto, explorei duas formas de lidar com eventos no JavaScript:

1. **Lógica de Estado (State Machine):** Para o sinaleiro, criei uma variável `estado` e usei estruturas condicionais (`if/else if`) para determinar qual cor deve aparecer. Isso é a base para aplicações que precisam "lembrar" o que aconteceu antes.
2. **Event Listeners:** Na segunda parte do projeto ("Falso Botão"), utilizei o método profissional `.addEventListener()`. Isso permite separar o JavaScript do HTML, mantendo o código mais limpo e organizado do que usar apenas `onclick` direto na tag.

## 📦 Como rodar o projeto

1. Clone este repositório.
2. Abra o arquivo `index.html` no seu navegador.
3. Interaja com os botões para ver as mudanças de cor e texto em tempo real.

---
Desenvolvido por **Fabio** durante estudos de Frontend e Interatividade Web.
