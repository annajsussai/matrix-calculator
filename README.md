<div align="center">
  <img src="./assets/logo.jpg" width="320" alt="Logos da Etec de Itanhaém e do Centro Paula Souza">
  <h1>Calculadora de Matrizes: Determinantes, Sistemas Lineares e Matriz Inversa</h1>
  <p><strong>Etec de Itanhaém • Estudos Avançados em Matemática e suas Tecnologias</strong></p>
</div>

<div align="center">
  <img src="https://img.shields.io/badge/HTML-5-orange" alt="HTML">
  <img src="https://img.shields.io/badge/CSS-3-blue" alt="CSS">
  <img src="https://img.shields.io/badge/JavaScript-Math.js-yellow" alt="JavaScript e Math.js">
  <img src="https://img.shields.io/badge/Ano-2023-6f42c1" alt="Ano 2023">
</div>

<div align="center">
  <p><a href="https://annajsussai.github.io/matrix-calculator/"><strong>🔗 Acesse o projeto</strong></a></p>
</div>

<p align="center">
  <img src="./assets/preview.png" alt="Demonstração do projeto" width="100%">
</p>

---

## Resumo do Projeto

A **Calculadora de Matrizes** é uma aplicação web que leva conteúdos de **Álgebra Linear** para a prática. Direto no navegador, sem instalar nada, é possível calcular **determinantes 3x3**, resolver **sistemas lineares 4x4** e encontrar a **matriz inversa**.

O projeto foi desenvolvido em **2023**, na **Etec de Itanhaém**, para a unidade curricular **Estudos Avançados em Matemática e suas Tecnologias**, parte dos **Projetos de Aprofundamento** da formação. A proposta une matemática e programação: conceitos como a **Regra de Cramer** e a **expansão de Laplace** são implementados em JavaScript, com o apoio da biblioteca Math.js no cálculo da inversa.

---

## Funcionalidades

<div align="center">
  <table>
    <thead>
      <tr>
        <th width="30%">Calculadora</th>
        <th width="70%">Descrição Detalhada</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><strong>Determinantes (Ordem 3)</strong></td>
        <td>Cálculo do determinante a partir dos valores inseridos em uma matriz <code>3x3</code>.</td>
      </tr>
      <tr>
        <td><strong>Sistemas Lineares (Ordem 4)</strong></td>
        <td>Resolução de um sistema <code>4x4</code> pela <code>Regra de Cramer</code>, com determinantes calculados pela expansão de <code>Laplace</code>.</td>
      </tr>
      <tr>
        <td><strong>Matriz Inversa</strong></td>
        <td>Cálculo da inversa de uma matriz de números reais (valores separados por vírgula, uma linha da matriz por linha de texto), com a biblioteca <code>Math.js</code>.</td>
      </tr>
    </tbody>
  </table>
</div>

---

## Tecnologias Utilizadas

- **HTML** - Estrutura da página e dos campos das matrizes.
- **CSS (Grid e Flexbox)** - Estilização da interface, animação de entrada e adaptação a telas menores.
- **JavaScript (Math.js)** - Lógica das calculadoras e operações matemáticas.

---

## Interface

- **Layout adaptável:** duas colunas em telas grandes e uma coluna em telas de até `768px`.
- **Animações:** os elementos entram na tela com uma transição suave em CSS.
- **Identidade visual:** tema escuro com detalhes em roxo, fonte Roboto e ilustração animada de um gato astronauta.
- **Mensagens de erro:** aviso para sistema sem solução única, entrada inválida e matriz não invertível.

---

## Como Utilizar?

1. Acesse [https://annajsussai.github.io/matrix-calculator/](https://annajsussai.github.io/matrix-calculator/).
2. Insira os valores na calculadora desejada.
3. Clique no botão correspondente para obter o resultado.

> **Atenção:** a matriz inversa só existe quando o determinante é diferente de zero. A Regra de Cramer também exige essa condição na matriz dos coeficientes.

---

*Trabalho acadêmico desenvolvido para a unidade curricular Estudos Avançados em Matemática e suas Tecnologias (Projetos de Aprofundamento) - Etec de Itanhaém (2023).*
