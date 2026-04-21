PLAN (planejar antes de codar)

Dev Júnior:
Beleza. Como a gente implementa isso?

Cortana:
Plano:

Criar rota /auth/login
Validar credenciais no banco
Gerar JWT
Criar middleware authMiddleware
Proteger rotas privadas

Arquivos:

routes/auth.js
services/authService.js
middlewares/auth.js

Critérios de aceite:

Login retorna token válido
Rotas protegidas rejeitam requests sem token
Token inválido retorna 401

Dev Júnior:
Faz sentido. Bora implementar.
