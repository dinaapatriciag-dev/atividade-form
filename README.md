# Atividade— Cadastro de Obras com Django Forms

## Objetivo

Nesta atividade, vocês deverão evoluir o projeto **Catálogo de Filmes e Séries**, permitindo que o cadastro de obras seja realizado diretamente pela aplicação, utilizando **ModelForm**.

Além da implementação desenvolvida em aula, serão solicitadas pequenas melhorias para consolidar os conceitos de **Views**, **Forms**, **Templates**, **URLs** e **ORM**.

---

## O que deve ser desenvolvido

Implemente um formulário para cadastro de obras seguindo o passo a passo realizado em aula.

Ao finalizar, o projeto deverá permitir que novas obras sejam cadastradas diretamente pelo site, sem a necessidade de utilizar o Django Admin.

Além disso, realize as seguintes melhorias:

### 1. Melhorias no formulário

- Altere o texto do botão para **Cadastrar obra**.
- Adicione um pequeno texto de orientação abaixo do título da página.

Exemplo:

> Preencha os dados abaixo para adicionar uma nova obra ao catálogo.

---

### 2. Melhorias na navegação

Adicione um botão para voltar ao catálogo na página de cadastro.

Exemplo:

```html
<a class="btn" href="{% url 'catalogo:index' %}">
    Voltar ao catálogo
</a>
```

---

### 3. Personalização dos campos

Personalize os rótulos (**labels**) do formulário no arquivo `forms.py`.

Por exemplo, altere o campo **titulo** para exibir um texto mais amigável.

```python
from django import forms
from .models import Obra

class ObraForm(forms.ModelForm):
    class Meta:
        model = Obra
        fields = ["titulo", "tipo", "ano", "genero", "descricao"]

        labels = {
            "titulo": "Título da obra",
        }
```

Após realizar esse exemplo, personalize os **demais campos** do formulário com rótulos adequados.

---

### 4. Cadastro de obras

Cadastre **pelo menos três obras** utilizando o formulário desenvolvido.

As obras cadastradas devem aparecer:

- na página inicial do catálogo;
- na página de detalhes;
- no Django Admin.

---

## Entrega

Enviar o link do repositório no GitHub contendo o projeto atualizado.

Como o banco de dados (`db.sqlite3`) normalmente não é enviado ao GitHub, crie uma pasta chamada **prints** na raiz do projeto contendo as seguintes evidências:

- `print1.png` — Página inicial do catálogo exibindo as obras cadastradas.
- `print2.png` — Página de cadastro da obra.
- `print3.png` — Página de detalhes de uma obra cadastrada.
- `print4.png` — Painel administrativo (`/admin`) exibindo as obras cadastradas.

---

## Critérios de avaliação

- Implementação correta do `ModelForm`.
- Funcionamento da view e da URL de cadastro.
- Funcionamento do formulário utilizando o método `POST`.
- Cadastro realizado com sucesso no banco de dados.
- Redirecionamento para a página inicial após o cadastro.
- Exibição correta das obras na listagem e na página de detalhes.
- Implementação das melhorias solicitadas.
- Organização e legibilidade do código.
- Envio do repositório no GitHub.
- Inclusão dos prints solicitados.

---

## Checklist

- [ ] O formulário abre corretamente.
- [ ] O formulário possui os cinco campos.
- [ ] Os labels foram personalizados.
- [ ] O botão de cadastro foi alterado para **Cadastrar obra**.
- [ ] Existe um texto de orientação na página de cadastro.
- [ ] Existe um botão para voltar ao catálogo.
- [ ] Pelo menos três obras foram cadastradas.
- [ ] As obras aparecem na página inicial.
- [ ] A página de detalhes funciona corretamente.
- [ ] As obras aparecem no Django Admin.
- [ ] O projeto foi enviado ao GitHub.
- [ ] A pasta **prints** foi adicionada ao repositório com todas as evidências solicitadas.
