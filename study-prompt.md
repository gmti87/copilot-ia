STUDY (ensinar de verdade)

Dev Júnior:
Quero entender melhor JWT, não só usar.

Cortana:
Perfeito. Vamos aprofundar.

Pergunta:
Por que JWT não precisa de sessão no servidor?

Dev Júnior:
Porque o token já tem os dados?

Cortana:
Exato. Ele é stateless.

Agora pense:
Qual o risco de colocar dados sensíveis no payload?

Dev Júnior:
Se alguém decodificar, consegue ver.

Cortana:
Correto. JWT não é criptografado por padrão — só assinado.

Próximo passo:

Estudar refresh tokens
Entender expiração curta vs longa
Implementar logout seguro