# Regra de Cramer: calculadora de sistemas lineares 3x3

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)

Calculadora web que resolve **sistemas de equações lineares 3x3** pela **Regra de Cramer**.
Ela calcula os determinantes (Δ, Δx, Δy e Δz) pela Regra de Sarrus e devolve os valores de **x**, **y** e **z**.

Fiz este projeto em 2021, durante a faculdade, para conferir as minhas listas de exercícios de álgebra linear.

**Demo:** <https://nvictorhugo.github.io/RegraDeCramer/regra-de-cramer/>

## Como usar

1. Informe os **9 coeficientes** da matriz, separados por vírgula, linha por linha (ex.: `2,1,-1,-3,-1,2,-2,1,2`).
2. Informe os **3 termos independentes**, separados por vírgula (ex.: `8,-11,-3`).
3. Calcule e veja os determinantes e a solução do sistema.

## Como funciona

Para o sistema `A · X = B`:

- `Δ = det(A)`
- `Δx`, `Δy` e `Δz` são os determinantes de `A` com a coluna de x, y ou z trocada por `B`
- `x = Δx / Δ`, `y = Δy / Δ`, `z = Δz / Δ` (só tem solução única quando `Δ ≠ 0`)

## Executar localmente

Não precisa de instalação. Abra `regra-de-cramer/index.html` no navegador.

## Autor

**Victor Hugo Martins Santos**: [LinkedIn](https://www.linkedin.com/in/victorhugoms/) · [GitHub](https://github.com/nVictorHugo)

---

<sub>**English:** A small web calculator (HTML, CSS, JavaScript) that solves 3x3 linear systems using Cramer's rule and Sarrus' rule for determinants.</sub>
