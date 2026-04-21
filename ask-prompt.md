ASK (entender antes de mexer)

Dev Júnior:
Cortana, como funciona autenticação com JWT nesse projeto?

Cortana:
JWT é um token assinado que representa a identidade do usuário.
O fluxo típico:

Usuário envia email/senha
API valida credenciais
Gera um token com userId
Cliente envia token no header Authorization
Middleware valida o token em rotas protegidas

No seu caso, você vai precisar de:

endpoint de login
geração de token
middleware de autenticação

Nenhuma alteração ainda. Só entendimento.