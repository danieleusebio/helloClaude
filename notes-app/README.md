# Notas — aplicação web

Aplicação web simples para registar notas. Cada nota contém apenas:

- **Data e hora de criação** (atribuída automaticamente)
- **Texto da nota**

Inclui autenticação: é necessário criar conta e iniciar sessão. Cada utilizador
só vê as suas próprias notas.

## Requisitos

- Python 3.9+
- Flask (`pip install -r requirements.txt`)

## Como executar

```bash
cd notes-app
pip install -r requirements.txt
python app.py
```

A aplicação fica disponível em http://127.0.0.1:5000.

1. Aceda a `/register` para criar uma conta.
2. Inicie sessão em `/login`.
3. Na página principal pode criar, listar e apagar notas.

## Detalhes técnicos

- **Base de dados:** SQLite (`notes.db`, criada automaticamente no arranque).
- **Palavras-passe:** guardadas com hash (Werkzeug, PBKDF2).
- **Sessões:** cookies assinados do Flask. Em produção, defina a variável de
  ambiente `SECRET_KEY` para um valor fixo e secreto (caso contrário é gerado
  um valor aleatório a cada arranque, o que invalida as sessões existentes).
