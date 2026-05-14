# 🎓 POO em JavaScript - Série de Estudos Node.js

---

## 📌 Visão Geral

Este projeto faz parte de uma **série de estudos em Node.js** com o objetivo de consolidar os conhecimentos em Programação Orientada a Objetos (POO) utilizando JavaScript. É um exercício prático focado em compreender e aplicar os pilares fundamentais da POO de forma objetiva e didática.

---

## 🎯 O que faz

Este projeto implementa um **sistema de gerenciamento de usuários** baseado em conceitos de POO, onde diferentes tipos de usuários (estudantes, administradores, docentes) possuem roles e permissões específicas.

### Estrutura de Classes

```
User (classe base)
  ├── Admin (herança)
  └── Docente (herança)
```

**Exemplos de funcionamento:**

- Criar usuários com atributos privados (nome, email, nascimento, role)
- Estender funcionalidades através de herança
- Utilizar getters para acessar dados encapsulados
- Criar métodos específicos para cada tipo de usuário

---

## 🛠️ Como funciona

### 1. **Encapsulamento**

Atributos privados usando a sintaxe `#` para proteger dados internos:

```javascript
class User {
  #nome;
  #email;
  #nascimento;

  constructor(nome, email, nascimento) {
    this.#nome = nome;
    this.#email = email;
    this.#nascimento = nascimento;
  }

  get nome() {
    return this.#nome; // acesso controlado
  }
}
```

### 2. **Herança**

Criação de subclasses que herdam comportamentos da classe base:

```javascript
class Admin extends User {
  criarCurso(nomeCurso, qtdVagas) {
    return `curso ${nomeCurso} criado com ${qtdVagas} vagas.`;
  }
}
```

### 3. **Execução**

Instanciar objetos e acessar seus métodos:

```javascript
const novoUser = new User("Juliana", "j@j.com", "2024-01-01");
console.log(novoUser.exibirInfos());
```

---

## 💡 O que aprendi

✅ **Encapsulamento** - Proteger dados com atributos privados usando `#`  
✅ **Herança** - Reutilizar código através de classes base e extensões  
✅ **Getters e Setters** - Controlar acesso aos atributos privados  
✅ **Módulos ES6** - Uso de `import` e `export` para organizar código  
✅ **Polimorfismo** - Métodos específicos para cada tipo de usuário  
✅ **Construtores** - Inicializar objetos com parâmetros obrigatórios e opcionais

---

## 🚀 Por que fazer projetos menores assim?

### 🎯 **Aprendizado Focado**

Projetos pequenos permitem estudar **um conceito por vez** sem sobrecarga de complexidade. Aqui focamos em POO pura.

### 🔄 **Ciclo Rápido de Feedback**

Erros ficam óbvios e fáceis de corrigir. Você vê o resultado imediatamente ao rodar `node index.js`.

### 📚 **Consolidação de Conceitos**

Implementar na prática (não só teoricamente) fixa o conhecimento de forma muito mais eficaz.

### 🧩 **Blocos Construtivos**

Estes pequenos projetos se tornam **referências e templates** para projetos maiores e mais complexos.

### 🎖️ **Portfolio e Confiança**

Demonstra compreensão profunda dos fundamentos - a melhor base para avançar em Node.js e JavaScript.

---

## 📂 Estrutura de Arquivos

```
POO JS/
├── User.js                 # Classe base com encapsulamento
├── Admin.js                # Subclasse que estende User
├── Docente.js              # Subclasse para docentes
├── index.js                # Ponto de entrada do programa
├── herancaPrototipo.js     # Exemplos de herança
├── objetoLiteral.js        # Comparação com objetos literais
├── new.js                  # Uso do operador new
├── package.json            # Configuração do projeto
└── README.md              # Este arquivo
```

---

## 🏃 Como executar

```bash
# Executar o arquivo principal
node index.js

# Ou testar outros arquivos
node herancaPrototipo.js
node objetoLiteral.js
```

---

## 📖 Recursos Estudados

- ✨ Classes ES6
- 🔐 Campos privados (`#`)
- 🧬 Herança de classes
- 🎛️ Getters e Setters
- 📦 Módulos (import/export)
- 🎨 Polimorfismo básico

---

**Status:** Finalizado | **Propósito:** Consolidar conhecimento em Node.js e POO em JavaScript
