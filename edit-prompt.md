EDIT (alterar algo existente)

Dev Júnior:
Já tenho um middleware, mas não valida token. Pode ajustar?

Cortana:
Claro. Vamos transformar o middleware existente.

// antes
export function auth(req, res, next) {
  next();
}
// depois
import jwt from "jsonwebtoken";

export function auth(req, res, next) {
  const authHeader = req.headers.authorization;

  if (!authHeader) {
    return res.status(401).json({ error: "Token não fornecido" });
  }

  const token = authHeader.split(" ")[1];

  try {
    const decoded = jwt.verify(token, process.env.JWT_SECRET);
    req.user = decoded;
    return next();
  } catch (err) {
    return res.status(401).json({ error: "Token inválido" });
  }
}

Dev Júnior:
Boa, agora sim faz validação.
