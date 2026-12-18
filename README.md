# WordPress - CV Pessoal (Neryvan Silva - 106363)

Projeto WordPress multi-contentor (`WordPress` + `MySQL` + `PhpMyAdmin`) com Docker Compose para a Ficha Laboratorial nº 6 de Engenharia de Software (ISCTE-IUL).

## Portas e URLs

- **WordPress (Site / CV):** http://localhost (porta `80`)
- **WordPress Admin:** http://localhost/wp-admin/
- **PhpMyAdmin:** http://localhost:8081/ (porta `8081`)

## Credenciais

### WordPress (`wp-admin`)
- **Utilizador:** `Nery`
- **Password:** `Iscte1$`

### Base de Dados MySQL / PhpMyAdmin
- **Utilizador:** `root`
- **Password:** `root_password_106363`
- **Base de dados:** `wordpress`

## Como executar

```bash
docker compose up -d
```
