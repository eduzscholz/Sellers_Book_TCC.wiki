# 📚 Wiki do Projeto – App Android para Vendedores Autônomos

## 🧭 Visão Geral

Este projeto consiste em um aplicativo Android desenvolvido para vendedores autônomos, com o objetivo de facilitar o gerenciamento de:

* Vendas realizadas
* Controle de estoque
* Cadastro e acompanhamento de clientes

A proposta é centralizar todas as informações essenciais do negócio em um único lugar, permitindo maior organização e tomada de decisão.

---

## 🎯 Funcionalidades Principais

### 📦 Gestão de Estoque

* Cadastro de produtos
* Atualização de quantidades
* Controle de entrada e saída

### 💰 Registro de Vendas

* Criação de vendas
* Associação de produtos
* Cálculo automático de valores

### 👥 Gestão de Clientes

* Cadastro de clientes
* Histórico de compras
* Informações de contato

---

## ⚙️ Instalação e Configuração

### Pré-requisitos

* Android Studio instalado
* SDK Android configurado
* Dispositivo físico ou emulador

### Passos

1. Clone o repositório:

   ```
   git clone <url-do-repositorio>
   ```
2. Abra o projeto no Android Studio
3. Aguarde a sincronização do Gradle
4. Execute o app em um dispositivo/emulador

---

## 🚀 Como Usar

### Fluxo básico:

1. Cadastre produtos no estoque
2. Cadastre clientes
3. Registre uma venda vinculando cliente e produtos
4. Acompanhe relatórios diretamente no app

---

## 🧱 Arquitetura do Projeto

### Estrutura de Pastas (exemplo)

```
/app
  /data        → Banco de dados e repositórios
  /ui          → Telas e componentes visuais
  /domain      → Regras de negócio
  /utils       → Funções auxiliares
```

### Padrões Utilizados

* MVVM (Model-View-ViewModel)
* Separação por camadas (UI, domínio, dados)

---

## 🗄️ Banco de Dados

* Tipo: (ex: SQLite / Room)
* Entidades principais:

  * Produto
  * Cliente
  * Venda

### Relacionamentos:

* Uma venda pode conter vários produtos
* Um cliente pode ter várias vendas

---

## 🧪 Testes

### Tipos de teste

* Testes unitários (lógica de negócio)
* Testes de interface (se aplicável)

### Executar testes:

```
./gradlew test
```

---

## 🤝 Contribuição

### Padrões

* Código limpo e organizado
* Nomes descritivos
* Comentários quando necessário

### Fluxo

1. Crie uma branch:

   ```
   git checkout -b minha-feature
   ```
2. Faça commits claros
3. Abra um Pull Request

---

## 📦 Build e Geração do APK

### Gerar APK:

1. No Android Studio:

   * Build → Build APK(s)

### Versão de release:

* Configurar assinatura (keystore)
* Gerar APK/Bundle assinado

---

## ⚠️ Problemas Conhecidos

* (Exemplo) Lentidão ao carregar grandes volumes de dados
* (Exemplo) Falha ao salvar sem conexão (se aplicável)

---

## ❓ FAQ

**O app funciona offline?**
Sim (ajuste conforme seu projeto).

**Os dados são salvos localmente?**
Sim, utilizando banco interno do dispositivo.

---

## 🔮 Melhorias Futuras

* Sincronização com nuvem
* Relatórios avançados
* Integração com meios de pagamento
* Backup automático

---

## 📄 Licença

Este projeto está sob a licença (definir: MIT, GPL, etc.).

---
