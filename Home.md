# Wiki do Projeto – App Android para Vendedores Autônomos

## Visão Geral

Este projeto consiste em um aplicativo Android desenvolvido para vendedores autônomos, com o objetivo de facilitar o gerenciamento de:

* Vendas realizadas
* Controle de estoque
* Cadastro e acompanhamento de clientes

A proposta é centralizar todas as informações essenciais do negócio em um único lugar, permitindo maior organização e tomada de decisão.

---

## Funcionalidades Principais

### Gestão de Estoque

* Cadastro de produtos
* Atualização de quantidades

### Registro de Vendas

* Criação de vendas
* Associação de produtos

### Gestão de Clientes

* Cadastro de clientes
* Informações de contato
* Se possui debito

---

## Instalação e Configuração

### Pré-requisitos

* Android Studio instalado
* SDK Android configurado
* Dispositivo físico ou emulador

### Passos

1. Clone o repositório:

   ```
   git clone https://github.com/eduzscholz/Sellers_Book_TCC
   ```
2. Abra o projeto no Android Studio
3. Aguarde a sincronização do Gradle
4. Execute o app em um dispositivo/emulador

---

## Como Usar

### Fluxo básico:

1. Cadastre produtos no estoque
2. Cadastre clientes
3. Registre uma venda vinculando cliente e produtos
4. Acompanhe relatórios diretamente no app

---

## Arquitetura do Projeto

### Estrutura de Pastas (exemplo)

```
/app
  /data        → Banco de dados e repositórios
  /ui          → Telas e componentes visuais
  /domain      → Regras de negócio
  /utils       → Funções auxiliares
```

## Banco de Dados

* Tipo: (ex: SQLite / Room)
* Entidades principais:

  * Produto
  * Cliente
  * Venda

### Relacionamentos:

* Uma venda pode conter vários produtos
* Um cliente pode ter várias vendas

---

## Testes

### Tipos de teste

* Testes unitários (lógica de negócio)
* Testes de interface (se aplicável)

## Melhorias Futuras

* Melhorias de UI
* Integração com meios de pagamento
* Busca em banco de imagens para produtos
* Historico de vendas
* Relacao de produtos vendidos

---

