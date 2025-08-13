# Sistema Bancário em Python

Este é um sistema bancário simples desenvolvido em Python que permite realizar **depósitos**, **saques** e visualizar o **extrato** da conta, seguindo regras pré-definidas.

---

## 📌 Funcionalidades

- **Depósito**:
  - Permite depositar valores positivos.
  - Registra cada depósito no extrato.

- **Saque**:
  - Limite de **3 saques diários**.
  - Valor máximo por saque: **R$ 500,00**.
  - Verifica se há saldo suficiente antes da operação.
  - Registra cada saque no extrato.

- **Extrato**:
  - Lista todos os depósitos e saques realizados.
  - Mostra o saldo atual da conta.
  - Caso não haja movimentações, informa que não foram realizadas operações.

---

## 🛠 Regras do Sistema

- Não é permitido depositar valores negativos ou nulos.
- Não é permitido sacar valores negativos ou nulos.
- O valor do saque não pode exceder o saldo disponível.
- Apenas **um usuário** é considerado nesta versão (v1).

---

## 📂 Estrutura do Programa

O programa é executado no terminal e apresenta o seguinte menu interativo:

