# 📝 Relatório Crítico 🔍

> [!NOTE]
> Análise crítica do repositório avaliado, cobrindo **organização do GitHub**, **arquitetura e tecnologias**, **ambiente de desenvolvimento** e **sugestões de melhoria**.

<table>
  <tr>
    <td width="800px">
      <div align="justify">
        Este <b>relatório</b> reúne as observações feitas sobre o projeto avaliado, destacando <i>pontos positivos</i> e <i>pontos de atenção</i>. O objetivo é <b>apontar melhorias concretas</b> na <i>organização do repositório</i>, na <i>documentação</i> e na <i>estrutura técnica</i>, seguindo as boas práticas de documentação recomendadas pelo <a href="https://github.com/joaopauloaramuni">Prof. Dr. João Paulo Aramuni</a>.
      </div>
    </td>
    <td>
      <div>
        <img src="https://joaopauloaramuni.github.io/image/logo_ES_vertical.png" alt="Logo Engenharia de Software" width="120px"/>
      </div>
    </td>
  </tr>
</table>

---

## 🚧 Tecnologias Avaliadas

![FastAPI](https://img.shields.io/badge/FastAPI-007ec6?style=for-the-badge&logo=fastapi&logoColor=white) ![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-007ec6?style=for-the-badge&logo=sqlalchemy&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-007ec6?style=for-the-badge&logo=nextdotjs&logoColor=white) ![Mailtrap](https://img.shields.io/badge/Mailtrap-007ec6?style=for-the-badge&logo=maildotru&logoColor=white)

---

## 📚 Índice
- [Organização do GitHub](#-organização-do-github)
- [Arquitetura e Tecnologias](#-arquitetura-e-tecnologias)
- [Ambiente de Desenvolvimento](#-ambiente-de-desenvolvimento)
- [Sugestões](#-sugestões)

---

## 📂 Organização do GitHub

O repositório foi criado a partir de um *setup* do backend, juntando as pastas `src` e `test` com os diagramas e o frontend.

### ⚠️ Pontos de atenção

- 📁 Foram criadas as pastas `/docs` e `/diagramas` separadamente — os diagramas deveriam estar dentro de `/docs`.
- 📁 A pasta `/sprints` também deveria estar dentro de `/docs`.
- 📚 `/docs` deveria ser o **centro de toda a documentação** do projeto.
- 👥 Não foram encontradas as **contribuições** dos integrantes.
- 🔁 O arquivo das *sprints* está **duplicado**.

> [!TIP]
> 💡 Estrutura sugerida para centralizar a documentação:
>
> ```
> .
> ├── /src                 # 📂 Código-fonte
> ├── /test                # 🧪 Testes
> └── /docs                # 📚 Toda a documentação do projeto
>     ├── /diagramas       # 🏗️ Diagramas
>     ├── /sprints         # 🗓️ Sprints (sem duplicatas)
>     └── /contribuicoes   # 👥 Contribuições dos integrantes
> ```

---

## 🏗 Arquitetura e Tecnologias

### ✅ Pontos positivos

| Área | Observação |
| :--- | :--- |
| 🖥️ **Back-end** | Bom uso de **FastAPI** e **SQLAlchemy**. |
| 💻 **Front-end** | Uso adequado de **Next.js**. |
| 📨 **E-mails** | Integração com **Mailtrap** para envio de e-mails. |
| 🧱 **Organização** | Arquitetura bem organizada, com funcionalidades e módulos separados de forma coesa. |

---

## 🔧 Ambiente de Desenvolvimento

### ✅ Pontos positivos

| Área | Observação |
| :--- | :--- |
| 🧰 **Framework** | Framework muito utilizado e de fácil entendimento. |

### ⚠️ Pontos de atenção

- 📖 A **documentação** é um pouco confusa, mas dá para entender.

---

## 💡 Sugestões

| Área | Problema | Sugestão |
| :--- | :--- | :--- |
| 🖥️ **Interface** | Interface confusa: a parte mais importante fica no final da página. | Criar uma página apenas para as **informações da conta**, separada do resgate. |
| 📝 **Cadastro** | Não há aviso de que o cadastro foi criado, e o usuário precisa voltar à tela de login para entrar. | Exibir um **card de confirmação** do cadastro e redirecionar para a página de login. |

---
