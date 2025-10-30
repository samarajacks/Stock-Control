# 📦 Stock-Control

> Uma aplicação de **controle de estoque** desenvolvida com **Angular 17** e **PrimeNG**, consumindo uma API **Node.js** e armazenando dados no **Prisma**.

---

## 🧠 Sobre o Projeto

O **Stock-Control** é uma aplicação web modularizada que permite gerenciar produtos, estoques e movimentações. O projeto utiliza **componentes Smart e Dumb**, comunicação entre componentes, gráficos com **PrimeChart** e **Chart.js**, formulários reativos, lazy loading para performance, rotas privadas e autenticação via **JWT e cookies**. Também conta com o tratamento de memory leaks e gerenciamento de estado usando **Subjects**.

---

## ⚙️ Tecnologias Utilizadas

|     Categoria     |       Tecnologia      |
|-------------------|-----------------------|
| **Framework**     | Angular (v17)         |
| **Biblioteca UI** | PrimeNG               |
| **Estilos**       | PrimeFlex / SCSS      |
| **Gráficos**      | PrimeChart / Chart.js |
| **Backend**       | Node.js               |
| **Banco de Dados**| Prisma                |
| **Autenticação**  | JWT / Cookies         |
| **Linguagem**     | TypeScript            |

---

## Como Executar o Projeto

1. **Front-End:** 
> Instale as dependências do projeto:
```bash
npm install
npm install primeng
npm install primeicons
npm install primeflex
npm install ngx-cookie-service
npm install chart.js
```
> Rodar o projeto com `ng s --o`

2. **Back-End:**
> Navegue até a pasta `api/stock-api`
> Execute o comando `npm run dev` (em caso de erro, excluir a pasta "nodemodules" e rodar o comando "npm install")

3. **Databases:**
> Utilziar o **Beekeeper Studio** com **SQL Lite** `stock-api/prisma/dev`