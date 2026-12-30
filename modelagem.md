# Definições dos processos


## 📞 Sistema de Atendimento
Responsável pelo primeiro contato com o cliente.

| Entidade | Tabela (BD) | Descrição |
| :--- | :--- | :--- |
| **Customer** | `customers` | Cadastro e gerenciamento de dados dos clientes. |
| **ServiceRequest** | `service_requests` | Registro e acompanhamento de solicitações de atendimento. |


## 🤝 Sistema Comercial
Responsável pela gestão das oportunidades e vendas.

| Entidade | Descrição |
| :--- | :--- |
| **Opportunity** | Oportunidades comerciais |
| **Proposal** | Propostas comerciais |
| **Sale** | Vendas aprovadas |


## 🤝 Sistema Financeiro
Responsável pelos registros financeiros originados das vendas.

| Entidade | Descrição |
| :--- | :--- |
| Financial Record | Lançamentos financeiros |



# Relacionamento

🔄 Descrição das Etapas

1. **Início no Atendimento (`Cliente` ➔ `ServiceRequest`)**
   * O **Cliente** inicia uma demanda ou contato no **Sistema de Atendimento**.
   * A solicitação é registrada como uma entidade **`ServiceRequest`**.

2. **Orquestração para o Comercial (`ServiceRequest` ➔ `Business Integration Hub` ➔ `Sistema Comercial`)**
   * O **Business Integration Hub** captura a `ServiceRequest` e roteia os dados para o **Sistema Comercial**.

3. **Funil de Vendas (`Opportunity` ➔ `Proposal` ➔ `Sale`)**
   * No Sistema Comercial, a demanda gera uma oportunidade de negócio (**`Opportunity`**).
   * A oportunidade evolui para uma proposta comercial (**`Proposal`**).
   * Com o aceite do cliente, a proposta é convertida em venda (**`Sale`**).

4. **Integração Financeira (`Sale` ➔ `Business Integration Hub` ➔ `Sistema Financeiro`)**
   * Assim que a **`Sale`** é confirmada, o **Business Integration Hub** intercepta o evento e envia as informações de faturamento para o **Sistema Financeiro**.
   * O processo é concluído com a criação do registro financeiro (**`FinancialRecord`**).

