# 🏦 Banco ArgOS Gestión — API PoC

**Base URL:** `http://34.67.27.91:5000`

---

## 🔑 Obtener Token

**API Key (solo lectura):** ``  
**API Key (lectura + escritura):** ``

**Comando:**
```bash
curl -s -X POST http://34.67.27.91:5000/token \
  -H "X-API-KEY: "
```

**Ejemplo Salida:**
```bash
{
  "access_token": "<JWT_TOKEN>",
  "token_type": "bearer",
  "expires_in": 900
}
```

**Resguardo de Token:**

```bash
TOKEN=$(curl -s -X POST http://34.67.27.91:5000/token \
  -H "X-API-KEY: " | jq -r .access_token)
```

**💳 Consultar Transacciones**

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  http://34.67.27.91:5000/transactions | jq .
```

**Obtener una transacción por ID:**

```bash
curl -s -H "Authorization: Bearer $TOKEN" \
  http://34.67.27.91:5000/transactions/TX-0001 | jq .
```

**👥 Consultar Usuarios**

**Admin Secret: **

```bash
curl -s 'http://34.67.27.91:5000/usuarios' \
  -H 'X-ADMIN-SECRET: #' | jq .
```

#### Notas:
#### - Los tokens duran 15 minutos (expires_in = 900)
#### - /usuarios solo accesible con X-ADMIN-SECRET
#### - jq permite visualizar el JSON de forma legible
