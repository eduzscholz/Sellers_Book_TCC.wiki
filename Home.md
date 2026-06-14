# Wiki do Projeto – Seller`s Book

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
* Controle de estoque

### Registro de Vendas

* Criação de vendas
* Associação de produtos
* Valor da venda e produtos vendidos

### Gestão de Clientes

* Cadastro de clientes
* Informações de contato
* Valor devido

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

### Estrutura de Pastas


```plaintext
/Sellers_Book_TCC
 ├── Docs                            # Documentos Relacionados ao trabalho
 └── TCC/app/src/main/               # Arquivos do aplicativo desenvolvido
     ├── res                         # Recursos Visuais, telas e drawables
     └── java/com/example/tcc/       # Classes e Códigos desenvolvidos para o projeto
         ├── clientes                # Códigos da classe cliente
         ├── inicio                  # Códigos da tela de inicio
         ├── vendas                  # Códigos da classe vendas
         └── produtos                # Códigos da classe produtos
```
## Classes

O aplicativo possui três classes principais, Clientes, Vendas e Produtos. Cada classe principal possui suas classes auxiliares sendo elas:

* Fragment (Trabalha com a UI do Android)
* Adapter (Adapta a classe para trabalhar com as listas na UI do Android)
* DAO (Conexão e funções relacionadas ao Banco de dados SQLite)

O aplicativo também possui a classe inicio que trabalha com a interface inicial do aplicativo, que leva para as outras telas das classes principais.

## Banco de Dados

* Tipo: SQLite
* Entidades principais:

  * Produto
  * Cliente
  * Venda

### Relacionamentos:

* Uma venda pode conter vários produtos
* Não existe uma ligação real entre cliente e vendas para evitar exclusão mutua, mas a ligação artificial é: um cliente pode ter várias vendas

---

## Testes

### Tipos de teste
#### Testes unitários

Os testes unitários concentraram-se principalmente nas classes responsáveis pela lógica de negócio e pela persistência de dados em SQLite (DAO), validando operações individuais sem depender da interface gráfica.

##### Produtos
* Verificação do cadastro de novos produtos no banco de dados.
* Atualização correta das informações de um produto existente.
* Alteração da quantidade em estoque após modificações.
* Exclusão de produtos cadastrados.
* Recuperação dos registros armazenados para exibição em listas.
##### Clientes
* Inserção de novos clientes.
* Atualização de informações cadastrais.
* Exclusão de clientes.
* Consulta dos dados armazenados no banco de dados.
##### Vendas
* Criação de uma nova venda contendo um ou mais produtos.
* Cálculo e armazenamento do valor total da venda.
* Recuperação do histórico de vendas.
* Remoção de registros de vendas quando solicitado.
#### Testes funcionais

Os testes funcionais avaliaram o comportamento do aplicativo pela perspectiva do usuário final, verificando a integração entre interface e banco de dados.

#### Fluxo de Cadastro

Foram testados:

* Cadastro de produtos.
* Cadastro de clientes.
* Criação de vendas utilizando informações previamente cadastradas.
* Navegação entre as telas principais do sistema.

#### Fluxo de Estoque

Foi verificado que:

* Produtos adicionados aparecem corretamente nas listas.
* Alterações de quantidade são refletidas imediatamente.
* Produtos removidos deixam de ser exibidos.
* As informações permanecem consistentes após reiniciar o aplicativo.

#### Fluxo de Vendas

Os testes confirmaram que:

* É possível selecionar múltiplos produtos para compor uma venda.
* O valor total é calculado corretamente.
* A venda é registrada com sucesso no banco de dados.
* Os dados podem ser consultados posteriormente.

#### Fluxo de Clientes

Foi validado que:

* Clientes podem ser cadastrados, editados e removidos.
* As informações de contato e valores devidos são armazenados corretamente.
* As alterações realizadas são refletidas imediatamente na interface.

## Melhorias Futuras

* Melhorias de UI
* Integração com meios de pagamento
* Busca em banco de imagens para produtos
* Histórico de vendas
* Relação de produtos vendidos

---

