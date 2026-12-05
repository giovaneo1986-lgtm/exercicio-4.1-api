\# Exercicio 4.1 - API REST de TODO list



API REST em FastAPI que gerencia tarefas em memoria (POST, GET e PUT).



\## Como rodar



pip install -r requirements.txt

python -m uvicorn app.main:app --port 8000



A API fica em http://localhost:8000. Reiniciar a API apaga as tarefas.



\## Rotas



\- GET  /health          -> {"status":"ok"}

\- POST /tarefas         -> cria tarefa {"titulo": "..."} (201)

\- GET  /tarefas         -> lista todas as tarefas

\- GET  /tarefas/{id}    -> uma tarefa (404 se nao existe)

\- PUT  /tarefas/{id}    -> atualiza {"titulo": "...", "concluida": true} (404 se nao existe)

