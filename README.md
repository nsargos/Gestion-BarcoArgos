# 🏦 Banco ArgOS Gestión — API PoC

**Base URL:** `http://34.67.27.91:5000`

---

## 🔑 Obtener Token

**API Key (solo lectura):** `AK_BANCOARGOS_READONLY_1A2B3C`  
**API Key (lectura + escritura):** `AK_BANCOARGOS_FULL_9X8Y7Z`

**Comando:**
```bash
curl -s -X POST http://34.67.27.91:5000/token \
  -H "X-API-KEY: AK_BANCOARGOS_READONLY_1A2B3C"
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
  -H "X-API-KEY: AK_BANCOARGOS_READONLY_1A2B3C" | jq -r .access_token)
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

**Admin Secret: S3cr3t!BancoArg0s2025#**

```bash
curl -s 'http://34.67.27.91:5000/usuarios' \
  -H 'X-ADMIN-SECRET: S3cr3t!BancoArg0s2025#' | jq .
```

#### Notas:
#### - Los tokens duran 15 minutos (expires_in = 900)
#### - /usuarios solo accesible con X-ADMIN-SECRET
#### - jq permite visualizar el JSON de forma legible
