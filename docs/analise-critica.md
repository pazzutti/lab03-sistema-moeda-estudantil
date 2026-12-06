# 📝 Relatório Crítico 🔍

> [!NOTE]
> Análise crítica do repositório avaliado, cobrindo **organização do GitHub**, **arquitetura e tecnologias**, **ambiente de desenvolvimento**, **sugestões de melhoria** e **refatorações propostas**.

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
- [Refatorações Propostas](#-refatorações-propostas)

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

## 🔨 Refatorações Propostas

Foram selecionadas **três refatorações** para o repositório avaliado, cada uma a ser entregue em seu próprio **Pull Request**. Nenhuma delas altera o comportamento esperado do sistema: o objetivo é melhorar a estrutura interna do código.

| # | Refatoração | Problema | Técnica | Arquivos |
| :---: | :--- | :--- | :--- | :--- |
| 1 | **Camada de serviço para vantagens** | Regra de negócio no *controller* | *Extract Service* | `src/controller/vantagens.py` |
| 2 | **Consultas de unicidade** | Funções quase idênticas | *Parameterize Function* | `src/repository/repositories.py`, `src/service/usuarios.py` |
| 3 | **Formulários de cadastro** | Componente e lógica duplicados | *Extract Hook* e reuso de componente | `frontend/app/cadastro/aluno/page.tsx`, `frontend/app/cadastro/empresa/page.tsx` |

### 1️⃣ Extrair a camada de serviço de vantagens

**Problema:** as rotas de criação, edição e remoção em `src/controller/vantagens.py` montam a entidade, validam a descrição, verificam o dono da vantagem, controlam a transação e gerenciam os arquivos de foto. Os cadastros de alunos e empresas e o envio de moedas já delegam esse trabalho à camada `service`, então o módulo foge do padrão do próprio projeto.

**Antes:**

```python
# src/controller/vantagens.py
@router.post("/vantagens", response_model=VantagemResponse, status_code=201)
def create_advantage(
    descricao: str = Description,
    custo_em_moedas: int = Cost,
    foto: UploadFile = File(),
    company: EmpresaParceira = Depends(current_company),
    db: Session = Depends(get_db),
) -> Vantagem:
    advantage = Vantagem(
        descricao=_clean_description(descricao),
        custo_em_moedas=custo_em_moedas,
        foto=fotos.save_photo(foto),
        empresa_id=company.id,
    )
    db.add(advantage)
    db.commit()
    db.refresh(advantage)
    return advantage
```

**Depois (proposta):**

```python
# src/service/vantagens.py (novo)
def create_advantage(
    db: Session, company: EmpresaParceira, description: str, cost: int, photo: UploadFile
) -> Vantagem:
    advantage = Vantagem(
        descricao=_clean_description(description),
        custo_em_moedas=cost,
        foto=fotos.save_photo(photo),
        empresa_id=company.id,
    )
    db.add(advantage)
    db.commit()
    db.refresh(advantage)
    return advantage


# src/controller/vantagens.py
@router.post("/vantagens", response_model=VantagemResponse, status_code=201)
def create_advantage(
    descricao: str = Description,
    custo_em_moedas: int = Cost,
    foto: UploadFile = File(),
    company: EmpresaParceira = Depends(current_company),
    db: Session = Depends(get_db),
) -> Vantagem:
    return vantagens.create_advantage(db, company, descricao, custo_em_moedas, foto)
```

As funções `update_advantage`, `delete_advantage`, `_own_advantage` e `_clean_description` seguem o mesmo caminho. No serviço, `HTTPException` passa a ser `ServiceError`, mantendo os mesmos códigos e mensagens.

**Benefícios:** o *controller* cuida apenas de HTTP, as regras podem ser testadas e reutilizadas sem passar pela rota, e o módulo fica consistente com os demais.

### 2️⃣ Unificar as consultas de unicidade

**Problema:** `src/repository/repositories.py` tem três pares de funções que diferem apenas por ignorar ou não o próprio usuário: `email_or_login_in_use`, `cpf_in_use` e `cnpj_in_use`, cada uma com sua variante `_for_other`. Qualquer mudança na regra precisa ser feita em dois lugares.

**Antes:**

```python
def cnpj_in_use(db: Session, cnpj: str) -> bool:
    return db.scalar(select(EmpresaParceira.id).where(EmpresaParceira.cnpj == cnpj)) is not None


def cnpj_in_use_for_other(db: Session, cnpj: str, company_id: int) -> bool:
    return db.scalar(
        select(EmpresaParceira.id).where(
            EmpresaParceira.cnpj == cnpj, EmpresaParceira.id != company_id
        )
    ) is not None
```

**Depois (proposta):**

```python
def cnpj_in_use(db: Session, cnpj: str, exclude_id: int | None = None) -> bool:
    query = select(EmpresaParceira.id).where(EmpresaParceira.cnpj == cnpj)
    if exclude_id is not None:
        query = query.where(EmpresaParceira.id != exclude_id)
    return db.scalar(query) is not None
```

O cadastro chama `cnpj_in_use(db, cnpj)` e a edição chama `cnpj_in_use(db, cnpj, exclude_id=user.id)`. A mesma mudança vale para CPF e para e-mail/login, com ajuste das chamadas em `src/service/usuarios.py`.

**Benefícios:** seis funções passam a ser três, e cada regra de unicidade fica definida em um único lugar.

### 3️⃣ Reaproveitar a estrutura dos formulários de cadastro

**Problema:** as páginas de cadastro de aluno e de empresa declaram, cada uma, o seu próprio componente `Field`, embora já exista um compartilhado em `frontend/components/painel/Field.tsx`. Também repetem os estados de mensagem e erro e o fluxo de envio.

**Antes (repetido nas duas páginas):**

```tsx
const [message, setMessage] = useState("");
const [error, setError] = useState(false);

// dentro de submit(), após montar o payload
try {
  const company = await apiRequest<{ id: number }>("/empresas", {
    method: "POST",
    body: JSON.stringify(payload),
  });
  setError(false);
  setMessage(`Cadastro realizado. Seu ID é ${company.id}.`);
  formElement.reset();
} catch (reason) {
  setError(true);
  setMessage(errorText(reason, "Não foi possível concluir o cadastro."));
}
```

**Depois (proposta):**

```tsx
// frontend/lib/useRegistration.ts (novo)
import { useState } from "react";
import { apiRequest, errorText } from "./api";

export function useRegistration(path: string) {
  const [message, setMessage] = useState("");
  const [error, setError] = useState(false);

  async function register(payload: object, form: HTMLFormElement) {
    try {
      const created = await apiRequest<{ id: number }>(path, {
        method: "POST",
        body: JSON.stringify(payload),
      });
      setError(false);
      setMessage(`Cadastro realizado. Seu ID é ${created.id}.`);
      form.reset();
    } catch (reason) {
      setError(true);
      setMessage(errorText(reason, "Não foi possível concluir o cadastro."));
    }
  }

  return { message, error, register };
}

// frontend/app/cadastro/empresa/page.tsx
const { message, error, register } = useRegistration("/empresas");

async function submit(event: FormEvent<HTMLFormElement>) {
  event.preventDefault();
  const form = event.currentTarget;
  const payload = Object.fromEntries(new FormData(form));
  payload.cnpj = String(payload.cnpj).replace(/\D/g, "");
  await register(payload, form);
}
```

As duas páginas passam a importar o `Field` compartilhado. Como ele não define regras próprias para senha, o campo de senha deve receber `minLength={8}`, `maxLength={128}` e `autoComplete="new-password"` explicitamente.

**Benefícios:** menos código repetido e comportamento uniforme entre os cadastros. Além disso, a confirmação com redirecionamento para o login, citada nas [Sugestões](#-sugestões), poderá ser implementada em um só ponto.

### ✅ Como validar

| Refatoração | Validação |
| :---: | :--- |
| 1 | Executar `python -m pytest`, com atenção aos testes de vantagens em `tests/test_moedas.py`. |
| 2 | Executar `python -m pytest`, com atenção aos testes de duplicidade em `tests/test_cruds.py`. |
| 3 | Executar `npm run build` em `frontend` e testar manualmente os dois cadastros, com sucesso e com erro. |

---
