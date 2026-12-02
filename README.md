<h1 align="center">👥 Employ: Cadastro de Funcionários</h1>

<p align="center">
  Sistema web em Laravel para cadastrar, buscar, editar e excluir funcionários e gerar relatórios em PDF por unidade.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/PHP-8.1+-777BB4?logo=php&logoColor=white" alt="PHP 8.1+" />
  <img src="https://img.shields.io/badge/Laravel-10-FF2D20?logo=laravel&logoColor=white" alt="Laravel 10" />
  <img src="https://img.shields.io/badge/MySQL-banco_de_dados-4479A1?logo=mysql&logoColor=white" alt="MySQL" />
  <img src="https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white" alt="Bootstrap 5" />
  <img src="https://img.shields.io/badge/DomPDF-relatórios-E34F26" alt="DomPDF" />
</p>

---

## 📌 Sobre o projeto

O **Employ** é uma aplicação MVC em Laravel para o RH gerenciar funcionários: dados pessoais, endereço, contratação, unidade (*facility*), cargo e regime de trabalho. Há também um **relatório em PDF** com os funcionários de cada unidade.

Construí o projeto para praticar o ciclo completo de uma aplicação Laravel: rotas, controllers, Eloquent, migrations, views Blade e integração com uma biblioteca de terceiros (geração de PDF).

## ✨ Funcionalidades

- **Cadastro de funcionários** com dados pessoais, endereço, datas de contratação e desligamento, unidade, cargo e observações
- **Regime de trabalho** (Full-Time / Part-Time) salvo como **JSON** no banco, com *cast* automático para array no model
- **Busca** por nome, unidade ou regime de trabalho
- **Detalhes, edição e exclusão** de funcionários
- **SSN protegido na listagem**: o número só aparece em uma página de detalhe separada
- **Máscara de SSN** (`000-00-0000`) aplicada no front com JavaScript
- **Relatório em PDF por unidade**: escolha a *facility* e o PDF é gerado com **DomPDF** e aberto no navegador
- Layout com **sidebar retrátil** e Bootstrap

## 🛠️ Tecnologias

| Tecnologia | Uso |
|---|---|
| [Laravel 10](https://laravel.com/) | Framework MVC (rotas, controllers, Eloquent, migrations) |
| PHP 8.1+ | Linguagem do back-end |
| MySQL | Banco de dados |
| Blade | Templates das views com layout compartilhado |
| [laravel-dompdf](https://github.com/barryvdh/laravel-dompdf) | Geração do relatório em PDF |
| Bootstrap 5 + JavaScript | Interface, sidebar e máscara de SSN |

## 🧭 Rotas

| Método | Rota | Descrição |
|---|---|---|
| `GET` | `/` | Lista e busca funcionários (`?search=`) |
| `GET` | `/register` | Formulário de cadastro |
| `POST` | `/create` | Salva um novo funcionário |
| `GET` | `/employee/{id}` | Detalhes do funcionário |
| `GET` | `/employeessn/{id}` | Detalhes com SSN visível |
| `GET` | `/edit/{id}` | Formulário de edição |
| `PUT` | `/employee/update/{id}` | Atualiza o funcionário |
| `DELETE` | `/delete/{id}` | Exclui o funcionário |
| `GET` | `/report` | Seleção de unidade para o relatório |
| `POST` | `/generate-report` | Gera o PDF da unidade escolhida |

## 🗂️ Estrutura principal

```
app/
├── Http/Controllers/
│   ├── EmployeeController.php   # CRUD e busca
│   └── ReportController.php     # Relatório em PDF
└── Models/Employee.php          # Model com cast de "items" (JSON → array)
database/migrations/
└── ..._create_employees_table.php
resources/views/
├── layouts/main.blade.php       # Layout base com sidebar
├── welcome.blade.php            # Listagem + busca
├── register.blade.php / edit.blade.php
├── employee.blade.php / employeessn.blade.php
├── report.blade.php             # Escolha da unidade
└── pdf.blade.php                # Template do PDF
routes/web.php
```

## 🚀 Como rodar

**Pré-requisitos:** PHP 8.1+, Composer e MySQL.

```bash
# 1. Clone o repositório
git clone https://github.com/DiegoReso/Employ-Laravel.git
cd Employ-Laravel

# 2. Instale as dependências
composer install

# 3. Configure o ambiente
cp .env.example .env
php artisan key:generate
```

Edite o `.env` com os dados do seu MySQL (crie o banco antes):

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=employ
DB_USERNAME=root
DB_PASSWORD=
```

```bash
# 4. Crie as tabelas
php artisan migrate

# 5. Suba o servidor
php artisan serve
```

Acesse **http://localhost:8000**.

## 📚 O que pratiquei

- Arquitetura **MVC** com Laravel
- **Eloquent ORM**: consultas com `where` / `orWhere` / `orWhereJsonContains`, `findOrFail`, *mass assignment* com `$fillable`
- **Migrations** e coluna **JSON** com *cast* no model
- Views **Blade** com layout e seções reutilizáveis
- Spoofing de métodos HTTP (`PUT` / `DELETE`) em formulários
- Integração com pacote de terceiros para **gerar PDF**

## 🔮 Melhorias futuras

- [ ] Validação dos dados com *Form Requests*
- [ ] Autenticação e controle de acesso
- [ ] Paginação na listagem
- [ ] Testes automatizados (PHPUnit)

## 👨‍💻 Autor

Feito por **Diego Reis**: [GitHub](https://github.com/DiegoReso)
