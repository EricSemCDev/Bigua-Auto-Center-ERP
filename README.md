# 🔧 Bígua Auto Center — ERP

> Sistema ERP completo para gestão de auto center, desenvolvido sob demanda para cliente real. Cobre todo o fluxo operacional — do cadastro de clientes e veículos até ordens de serviço, estoque, vendas e contabilidade.

---

## 🚀 Sobre o Projeto

O **Bígua ERP** é uma aplicação full-stack desenvolvida para automatizar e centralizar a gestão de um auto center. O sistema elimina processos manuais e oferece controle total sobre as operações do negócio em um único lugar.

**Status:** 🚧 Em desenvolvimento ativo

---

## ✨ Funcionalidades

- 🔐 **Autenticação e Permissões** — Login seguro com sistema de cargos e permissões por colaborador
- 👥 **Gestão de Clientes e Veículos** — Cadastro completo com histórico de atendimentos
- 🛠️ **Ordens de Serviço** — Abertura, acompanhamento e encerramento de OS com itens e pareceres
- 📦 **Controle de Estoque** — Produtos, notificações de estoque baixo e status em tempo real
- 💰 **Vendas e Pagamentos** — Registro de vendas com múltiplas formas de pagamento
- 👔 **Gestão de Colaboradores** — Cargos, permissões e metas por colaborador
- 📊 **Metas e Progresso** — Acompanhamento de metas individuais e da equipe

---

## 🛠️ Tecnologias

**Frontend**
- React.js + Vite
- Tailwind CSS
- React Hook Form
- React Router DOM

**Backend**
- Sails.js (Node.js)
- PostgreSQL
- JWT (Autenticação)
- REST API

---

## 🏗️ Arquitetura

```
├── frontend/          # React + Vite
│   ├── src/
│   │   ├── pages/     # Login, Home, Configuração
│   │   ├── components/# Componentes reutilizáveis
│   │   ├── services/  # Comunicação com a API
│   │   ├── hooks/     # Custom hooks
│   │   └── context/   # Contextos globais (Modal, Auth)
│
└── backend/           # Sails.js
    └── api/
        ├── controllers/ # 252 endpoints REST
        ├── models/      # 31 models (Cliente, OS, Estoque...)
        └── policies/    # Autenticação e autorização
```

---

## 📋 Principais Models

| Model | Descrição |
|-------|-----------|
| `Cliente` | Cadastro de clientes |
| `Veiculo` | Veículos vinculados aos clientes |
| `OrdemServico` | Gestão completa de OS |
| `OrdemVenda` | Registro de vendas |
| `Produto` | Controle de estoque |
| `Colaborador` | Equipe com cargos e permissões |
| `Meta` | Metas e progresso da equipe |
| `FormaPagamento` | Formas de pagamento disponíveis |

---

## 👨‍💻 Equipe

Projeto desenvolvido em equipe como sistema sob demanda para cliente real.

| Dev | GitHub |
|-----|--------|
| Eric Gabriel | [@EricSemCDev](https://github.com/EricSemCDev) |

---

## 📌 Nota

O código-fonte completo é mantido em repositório privado por ser um sistema comercial desenvolvido para cliente. Este repositório é uma vitrine pública do projeto.
