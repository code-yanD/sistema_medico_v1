# Sistema Médico

Sistema desenvolvido em **Python** utilizando o **Django** para gerenciamento de médicos, pacientes e consultas.

Este projeto foi desenvolvido durante a disciplina de **Estrutura de Dados**, no curso de **Análise e Desenvolvimento de Sistemas**, com o objetivo de praticar conceitos fundamentais do framework Django, modelagem de dados, relacionamentos entre entidades e operações CRUD utilizando o painel administrativo.

---

## Funcionalidades

- CRUD de médicos
- CRUD de pacientes
- CRUD de consultas
- Relacionamento entre médicos e pacientes
- Controle do status das consultas
- Upload de imagens
- Gerenciamento dos registros através do Django Admin

---

## Tecnologias utilizadas

- Python
- Django
- SQLite
- Pillow

---

## Como executar

1. Clone este repositório:

```bash
git clone https://github.com/code-yanD/sistema-medico.git
```

2. Acesse a pasta do projeto:

```bash
cd sistema-medico
```

3. Crie um ambiente virtual:

```bash
python -m venv venv
```

4. Ative o ambiente virtual.

Windows:

```bash
venv\Scripts\activate
```

Linux/macOS:

```bash
source venv/bin/activate
```

5. Instale as dependências:

```bash
pip install -r requirements.txt
```

6. Execute as migrações:

```bash
python manage.py migrate
```

7. Crie um superusuário:

```bash
python manage.py createsuperuser
```

8. Inicie o servidor:

```bash
python manage.py runserver
```

9. Acesse o painel administrativo:

```text
http://127.0.0.1:8000/admin
```

---

## Conceitos praticados

Durante o desenvolvimento deste projeto foram utilizados conceitos como:

- Django ORM
- Modelagem de banco de dados
- Relacionamentos com ForeignKey
- CRUD utilizando o Django Admin
- Migrações
- Upload de imagens
- Banco de dados SQLite

---

## Status

Projeto concluído.
