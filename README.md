# 🌳 Estruturas de Dados em Java

Projeto acadêmico desenvolvido em Java para estudar e implementar estruturas de dados fundamentais, com foco em **Árvores Binárias de Busca e Listas Encadeadas**.

O projeto apresenta operações de manipulação, organização e busca de elementos, demonstrando como essas estruturas podem ser implementadas utilizando classes e referências entre nós.

## 🚀 Funcionalidades

### 🌳 Árvore Binária de Busca

- Inserção de caracteres na árvore, respeitando a ordem alfabética.
- Busca de elementos por caractere.
- Remoção de nós da árvore.
- Percurso In-Order para exibição dos elementos em ordem crescente.
- Associação de listas encadeadas de nomes a cada nó da árvore.

### 📋 Listas Encadeadas

- Inserção de elementos no início e no final.
- Remoção de elementos do início e do final.
- Exibição dos elementos da lista.
- Cálculo do comprimento da lista.
- Identificação de elementos maiores que determinado valor.
- Busca da última ocorrência de uma chave.
- Concatenação de listas.
- Separação de uma lista a partir de uma chave.
- Intercalação de duas listas.
- Inversão da ordem dos elementos.

### 🔎 Índice Alfabético

O projeto também implementa um índice de nomes utilizando uma Árvore Binária de Busca.

Cada nó representa uma letra do alfabeto e possui uma lista encadeada para armazenar nomes que começam com aquela letra.

Os nomes são organizados e exibidos por meio do percurso In-Order da árvore.

## 🛠️ Tecnologias e conceitos utilizados

- Java
- Estruturas de Dados
- Árvore Binária de Busca (BST)
- Lista Encadeada Simples
- Nós e referências
- Algoritmos de busca
- Inserção e remoção de elementos
- Recursividade
- Percurso In-Order
- Manipulação de ponteiros e referências entre objetos

## 📁 Estrutura do projeto

| Arquivo | Responsabilidade |
|---|---|
| `ArvoreBinaria.java` | Implementação da árvore binária de busca |
| `Celula.java` | Representação dos nós da árvore |
| `IndiceArvoreBinaria.java` | Construção e execução do índice alfabético |
| `ListaEncadeada.java` | Implementação de lista encadeada de inteiros |
| `ListaEncadeadaString.java` | Implementação de lista encadeada de nomes |
| `No.java` | Nó da lista de inteiros |
| `NoString.java` | Nó da lista de strings |
| `Main.txt` | Exemplo de execução das operações com listas encadeadas |

## ▶️ Como executar

**Pré-requisitos:**
- Java JDK instalado.
- Terminal ou IDE de sua preferência.

**1. Clone o repositório:**

```bash
git clone https://github.com/CaioCusto/Estruturas-de-Dados-em-Java.git
```

**2. Entre na pasta do projeto:**

```bash
cd ArvoreBinaria_ESD
```

**3. Compile os arquivos Java:**

```bash
javac *.java
```

**4. Execute o índice alfabético:**

```bash
java IndiceArvoreBinaria
```

Para testar as operações de listas encadeadas, utilize o código disponível em `Main.txt`, salvando-o como `Main.java` antes da compilação.

## 🎯 Objetivo acadêmico

O projeto tem como objetivo desenvolver conhecimentos práticos sobre estruturas de dados, compreendendo o funcionamento de árvores binárias de busca e listas encadeadas, além de implementar algoritmos de manipulação e organização de elementos utilizando Java.

---

**Projeto acadêmico — Estruturas de Dados | Licenciatura em Computação**
