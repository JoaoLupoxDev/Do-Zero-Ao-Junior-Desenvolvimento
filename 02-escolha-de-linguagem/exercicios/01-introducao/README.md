# 🏋️ Exercícios Práticos — Módulo 02: Escolha de uma Linguagem

> **Milestone:** Aprender o Básico  
> **Linguagens contempladas:** Python (`python/`) e Java (`java/`)  
> **Trilha Do Zero ao Júnior — AWS Student Builder Group SENAI CIMATEC**

Aprender a sintaxe de uma linguagem de programação é apenas metade do caminho; a consolidação real acontece quando você transforma lógica em código executável, testa cenários de borda e depura os próprios erros.

Este caderno reúne **6 exercícios progressivos** que cobrem todos os fundamentos da milestone **Aprender o Básico**:
1. Sintaxe básica, entrada e saída de dados
2. Tipos primitivos e operadores
3. Estruturas condicionais
4. Estruturas de repetição
5. Vetores e listas dinâmicas (`list` / `Array` / `ArrayList`)
6. Arrays multidimensionais (Matrizes)

---

## 📂 Como Organizar suas Resoluções

Os enunciados abaixo são **independentes de linguagem**. Você deve resolver todos os exercícios utilizando a linguagem que escolheu para esta trilha e salvar seus arquivos na pasta correspondente:

| Linguagem | Pasta de Destino | Convenção de Nomes | Como Executar |
| :--- | :--- | :--- | :--- |
| 🐍 **Python** | [`python/`](./python/) | `ex01_nome.py` (snake_case) | `python ex01_nome.py` |
| ☕ **Java** | [`java/`](./java/) | `Ex01Nome.java` (PascalCase) | `javac Ex01Nome.java && java Ex01Nome` |

> [!TIP]
> Antes de começar, garanta que o seu ambiente de desenvolvimento (Python 3 ou JDK + variáveis de ambiente) está configurado corretamente conforme os guias em [`../../python/01-introducao/`](../../python/01-introducao/) ou [`../../java/01-introducao/`](../../java/01-introducao/).

> [!IMPORTANT]
> **Boas práticas obrigatórias nas resoluções:**
> - Comente os trechos principais explicando o raciocínio lógico adotado.
> - Use nomes de variáveis descritivos (evite `a`, `b`, `x1`).
> - Teste todos os casos de exemplo antes de abrir o Pull Request.

---

## 📋 Lista de Exercícios Propostos

### Exercício 01 — Cartão de Apresentação no Terminal
**Tema:** Sintaxe Básica, Entrada e Saída de Dados (`input`/`print` ou `Scanner`/`System.out`)  
**Arquivo esperado:** `python/ex01_apresentacao.py` | `java/Ex01Apresentacao.java`

#### Enunciado
Crie um programa que leia pelo terminal as informações básicas de um(a) estudante da trilha:
- Nome completo (texto)
- Idade (número inteiro)
- Linguagem escolhida (texto)
- Horas de estudo por semana (número decimal)

Ao final, exiba um resumo formatado no terminal mostrando os dados cadastrados e uma mensagem de boas-vindas.

#### Exemplo de Entrada e Saída
| Entrada | Saída Esperada |
| :--- | :--- |
| Nome: `Ana Silva`<br>Idade: `20`<br>Linguagem: `Python`<br>Horas/semana: `6.5` | `=== Cadastro na Trilha ===`<br>`Estudante: Ana Silva (20 anos)`<br>`Trilha escolhida: Python`<br>`Meta semanal: 6.5 horas de estudo`<br>`Bem-vinda, Ana Silva! Bons estudos!` |

---

### Exercício 02 — Calculadora de Viagem e Conversão de Tipos
**Tema:** Tipos Primitivos, Conversão (*Casting*) e Operadores Aritméticos  
**Arquivo esperado:** `python/ex02_calculadora_viagem.py` | `java/Ex02CalculadoraViagem.java`

#### Enunciado
Um motorista precisa estimar o custo e a duração de uma viagem de carro. Escreva um programa que receba:
- Distância total da viagem em quilômetros (`km`, número decimal)
- Consumo médio do veículo em `km/L` (número decimal)
- Preço do litro do combustível em reais (número decimal)
- Velocidade média estimada em `km/h` (número inteiro)

O programa deve calcular e exibir (com **2 casas decimais**):
1. Quantidade estimada de litros necessários (`distancia / consumo`)
2. Custo total estimado com combustível (`litros * preco`)
3. Tempo estimado de viagem em horas (`distancia / velocidade`) — atenção à divisão inteira em Java!

#### Exemplo de Entrada e Saída
| Entrada | Saída Esperada |
| :--- | :--- |
| Distância: `300`<br>Consumo: `12.5`<br>Preço/L: `5.80`<br>Velocidade: `80` | `Litros necessários: 24.00 L`<br>`Custo total: R$ 139.20`<br>`Tempo estimado: 3.75 horas` |

---

### Exercício 03 — Sistema de Avaliação e Aprovação Escolar
**Tema:** Estruturas Condicionais (`if`, `elif`/`else if`, `else`, `switch` e Operadores Lógicos)  
**Arquivo esperado:** `python/ex03_aprovacao_escolar.py` | `java/Ex03AprovacaoEscolar.java`

#### Enunciado
Desenvolva um programa que leia **3 notas** (de `0.0` a `10.0`) e o **percentual de frequência** (de `0` a `100`) de um(a) estudante. Calcule a média aritmética simples e determine a situação final seguindo as regras abaixo:

1. Se qualquer nota estiver fora do intervalo `[0, 10]` ou a frequência fora de `[0, 100]`, exiba `Dados inválidos`.
2. Se a frequência for **menor que 75%**, a situação é `Reprovado por falta` (independentemente da média).
3. Caso a frequência seja **maior ou igual a 75%**:
   - Média `>= 7.0`: `Aprovado`
   - Média `>= 5.0` e `< 7.0`: `Recuperação`
   - Média `< 5.0`: `Reprovado por nota`

#### Exemplos de Entrada e Saída
| Entrada | Saída Esperada |
| :--- | :--- |
| Notas: `8.0`, `7.5`, `6.5` \| Frequência: `85` | `Média: 7.33 — Situação: Aprovado` |
| Notas: `6.0`, `5.5`, `6.0` \| Frequência: `90` | `Média: 5.83 — Situação: Recuperação` |
| Notas: `9.0`, `9.5`, `10.0` \| Frequência: `60` | `Média: 9.50 — Situação: Reprovado por falta` |

---

### Exercício 04 — Simulador de Cofre com Tentativas Limitadas e Estatísticas
**Tema:** Estruturas de Repetição (`while`, `do-while`, `for`, `break` e `continue`)  
**Arquivo esperado:** `python/ex04_repeticao_cofre.py` | `java/Ex04RepeticaoCofre.java`

#### Enunciado
Este exercício é dividido em duas partes no mesmo programa:

- **Parte A (Validação com `while` / `do-while`):** Defina uma senha fixa no código (ex.: `"cimatec2026"`). Peça ao usuário para digitar a senha. Ele tem no máximo **3 tentativas**. Se acertar, exiba `Acesso liberado!` e avance para a Parte B. Se errar 3 vezes, exiba `Acesso bloqueado!` e encerre o programa.
- **Parte B (Processamento com `for`):** Com o acesso liberado, solicite um número inteiro positivo `N`. Usando um laço de repetição, percorra de `1` até `N` e calcule:
  - A soma de todos os números **pares** no intervalo.
  - A quantidade de números **ímpares** no intervalo.

#### Exemplo de Entrada e Saída
| Entrada | Saída Esperada |
| :--- | :--- |
| Tentativa 1: `1234`<br>Tentativa 2: `cimatec2026`<br>Número `N`: `10` | `Senha incorreta. Restam 2 tentativas.`<br>`Acesso liberado!`<br>`Soma dos pares (1 a 10): 30`<br>`Quantidade de ímpares (1 a 10): 5` |

---

### Exercício 05 — Gerenciador de Notas com Vetores e Listas Dinâmicas
**Tema:** Vetores, Listas (`list` em Python) e Arrays / `ArrayList` (em Java)  
**Arquivo esperado:** `python/ex05_vetores_notas.py` | `java/Ex05VetoresNotas.java`

#### Enunciado
Crie um programa que permita registrar notas de uma turma em uma lista dinâmica (`list` em Python / `ArrayList<Double>` em Java):
1. Leia notas continuamente até que o usuário digite `-1` (condição de parada).
2. Se nenhuma nota válida for informada, exiba uma mensagem avisando que a lista está vazia.
3. Caso existam notas, calcule e exiba:
   - Todas as notas cadastradas (na ordem inserida e em ordem crescente).
   - Quantidade total de notas.
   - Média geral da turma.
   - Maior e menor nota registrada.
   - Quantas notas ficaram **acima da média** geral.

#### Exemplo de Entrada e Saída
| Entrada | Saída Esperada |
| :--- | :--- |
| `7.0`, `8.5`, `5.0`, `9.5`, `-1` | `Notas cadastradas: [7.0, 8.5, 5.0, 9.5]`<br>`Ordenadas: [5.0, 7.0, 8.5, 9.5]`<br>`Total: 4 \| Média: 7.50`<br>`Maior nota: 9.50 \| Menor nota: 5.00`<br>`Notas acima da média: 2` |

---

### Exercício 06 — Mapa de Assentos com Matriz Bidimensional
**Tema:** Arrays Multidimensionais (Matrizes `N x M` e laços aninhados)  
**Arquivo esperado:** `python/ex06_matriz_assentos.py` | `java/Ex06MatrizAssentos.java`

#### Enunciado
Um pequeno auditório possui **3 fileiras** e **4 cadeiras por fileira** (uma matriz `3 x 4`).
1. Inicialize a matriz com o caractere `'L'` em todas as posições (indicando assento **Livre**).
2. Permita que o usuário reserve **3 assentos**, informando para cada reserva o índice da fileira (`0` a `2`) e da cadeira (`0` a `3`).
   - Se a posição for inválida ou já estiver ocupada (`'O'`), informe o erro e peça novamente sem perder a reserva.
   - Caso contrário, marque a posição com `'O'` (**Ocupado**).
3. Ao final, imprima o mapa completo do auditório formatado em grade (linhas e colunas) e informe o total de assentos ocupados e livres.

#### Exemplo de Saída Esperada
```text
=== Mapa do Auditório ===
    C0  C1  C2  C3
F0 [ O ] [ L ] [ L ] [ L ]
F1 [ L ] [ O ] [ L ] [ L ]
F2 [ L ] [ L ] [ L ] [ O ]

Total ocupados: 3 | Total livres: 9
```

---

## ✅ Checklist antes de Enviar seu Pull Request

- [ ] Todos os 6 exercícios foram resolvidos na pasta da minha linguagem (`exercicios/01-introducao/python/` ou `exercicios/01-introducao/java/`).
- [ ] Todos os arquivos executam/compilam sem erros a partir do terminal.
- [ ] O código está limpo, bem indentado e comentado de forma didática.
- [ ] Os casos de exemplo deste `README.md` foram testados e produzem a saída esperada.

---

[⬅️ Voltar para o Índice de Exercícios](../README.md) · [📚 Voltar para o Módulo 02](../../README.md)
