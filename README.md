# 🛒 Desafio DIO | Refinando um Projeto Conceitual de Banco de Dados — E-Commerce

![Status](https://img.shields.io/badge/Status-Conclu%C3%ADdo-brightgreen)
![Modelagem](https://img.shields.io/badge/Modelagem-ER%20%2F%20EER-blue)
![Ferramenta](https://img.shields.io/badge/Ferramenta-Mermaid.js-ff69b4)
![Plataforma](https://img.shields.io/badge/Plataforma-DIO-orange)

Projeto desenvolvido como desafio prático na plataforma **[DIO (Digital Innovation One)](https://www.dio.me/)**, aplicando 
fundamentos no curso **Formação SQL Database Specialist**.
**Modelagem Conceitual e Lógica de Banco de Dados (ER/EER)** para estruturar a base de dados de uma plataforma completa de E-Commerce.

---

## 📋 Enunciado e Contexto do Desafio

> *"Modelamos juntos um contexto reduzido de e-commerce. Agora é a sua vez, podes escolher a ferramenta de modelagem para realizar o desafio. Contudo, fique atento! Caso opte por uma variação do modelo entidade-relacionamento, será preciso especificar as PK e FKs corretamente. Apesar desse conceito não ser utilizado na modelagem conceitual, exploramos brevemente suas definições. Sendo assim, seu entregável será o esquema conceitual para o cenário de E-commerce."*
>
> — **Instrutora:** Juliana Mascarenhas
> **📌 Nota de Escopo:** Embora o módulo contemple estudos de caso introdutórios em outros domínios (como *Ordem de Serviço* e *Universidade*), este repositório concentra-se exclusivamente no **cenário oficial de E-Commerce** proposto para o desafio final, garantindo maior rigor técnico nas regras de negócio, integridade referencial e normalização das entidades.

### 🎯 Requisitos Obrigatórios de Refinamento

A partir do esquema inicial apresentado em aula, o modelo foi expandido e refinado para atender rigorosamente às seguintes regras de negócio:

1. **Cliente PJ e PF:** Uma conta de cliente pode ser **Pessoa Jurídica (PJ)** ou **Pessoa Física (PF)**, mas nunca pode possuir as duas informações simultaneamente (especialização exclusiva/disjunta).
2. **Pagamento:** Um cliente pode ter cadastrado mais de uma forma de pagamento e utilizá-las em seus pedidos.
3. **Entrega:** O controle logístico do pedido deve possuir **status da entrega** e **código de rastreio**.

---

## 🗺️ Diagrama Entidade-Relacionamento (ER)

![Diagrama ER E-Commerce](./ECOMMERCE/ecommerce_imagem.png)

---

## 🛠️ Como o Projeto Foi Construído

1. **Levantamento de Requisitos e Regras de Negócio:** Análise do escopo reduzido de e-commerce para identificar gargalos de integridade referencial, especialmente na distinção entre perfis de clientes, múltiplas modalidades financeiras e rastreabilidade logística.
2. **Normalização e Definição de Chaves:** Estruturação de **15 entidades** normalizadas com definição explícita de **Chaves Primárias (`PK`)**, **Chaves Estrangeiras (`FK`)**, **Chaves Únicas (`UK`)** para documentos (`CPF` e `CNPJ`) e resolução de relacionamentos muitos-para-muitos (`N:M`) por meio de tabelas associativas.
3. **Modelagem como Código (Diagram as Code):** Utilização da sintaxe declarativa **Mermaid (`erDiagram`)** para versionar a estrutura do banco de dados de forma limpa, auditável e independente de ferramentas proprietárias, gerando a representação visual de alta precisão.

---

## 🔍 Detalhamento das Soluções Aplicadas

### 1. Especialização Exclusiva de Cliente (`PF` vs. `PJ`)
Para garantir que um mesmo cadastro não acumule dados de Pessoa Física e Pessoa Jurídica simultaneamente:
- A entidade central **`CLIENTE`** armazena os dados comuns (`idCliente`, `nome`, `email`, `endereco`) e o discriminador `tipo_cliente` (`PF` ou `PJ`).
- As entidades especializadas **`PESSOA_FISICA`** (`cpf`, `data_nascimento`) e **`PESSOA_JURIDICA`** (`cnpj`, `razao_social`) herdam a chave primária `idCliente` como **`PK, FK`**, mantendo cardinalidade opcional exclusiva (`||--o|`) e impedindo duplicidade de perfil.

### 2. Múltiplas Formas de Pagamento
Para permitir que o cliente cadastre diversas opções de pagamento e pague um pedido com uma ou mais modalidades:
- **`FORMA_PAGAMENTO`** vincula-se a **`CLIENTE`** (`1:N`), permitindo cadastrar múltiplos métodos (Cartão de Crédito, Boleto, Pix) com seus respectivos detalhes.
- **`PAGAMENTO`** atua como entidade transacional vinculada tanto ao **`PEDIDO`** quanto à **`FORMA_PAGAMENTO`**, registrando o `valor` pago e o `status_pagamento`.

### 3. Controle e Rastreamento Logístico
Para acompanhar o ciclo de vida pós-compra:
- A entidade **`ENTREGA`** relaciona-se diretamente com **`PEDIDO`** (`1:1`), armazenando `status_entrega` (ex.: *Em separação*, *Em trânsito*, *Entregue*), `codigo_rastreio`, `data_envio` e `data_entrega`.

### 4. Cadeia de Suprimentos, Estoque e Marketplace
O modelo também contempla toda a operação comercial e logística do e-commerce:
- **Catálogo e Pedidos:** `PRODUTO` e `PEDIDO` conectados pela tabela associativa `ITEM_PEDIDO` (controlando `quantidade` por item).
- **Fornecedores e Terceiros (Marketplace):** `FORNECEDOR` (`PRODUTO_FORNECEDOR`) e `TERCEIRO_VENDEDOR` (`PRODUTO_VENDEDOR`) garantindo rastreabilidade da origem de cada produto.
- **Gestão de Estoque:** `ESTOQUE` e `ESTOQUE_PRODUTO` controlando a disponibilidade física por localidade.

---

## 📁 Estrutura do Repositório

```text
├── ECOMMERCE/
│   └── ecommerce_imagem.png   # Diagrama Entidade-Relacionamento refinado.
└── README.md                  # Documentação completa do desafio e decisões de modelagem.
```

---

## 🤝 Conecte-se Comigo

<p align="center">
  <img src="https://github.com/HigorCamposGit.png" width="100px" style="border-radius: 50%;" alt="Foto de Higor de Campos" /><br />
  <b>Projeto atualizado por:</b> <a href="https://github.com/HigorCamposGit">Higor de Campos</a>
</p>

---
