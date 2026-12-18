# MV-48: Configurar dominio propio y HTTPS

**Responsable:** Brandon Alejandro Pedraza Valdez  
**Sprint:** 6  
**Estado:** Completado  

---

## 1. Dominio

El sitio se sirve desde **`maestrovirtual.org`**, con `www.maestrovirtual.org` como dominio canónico. Ambos están agregados al proyecto en *Vercel → Project → Settings → Domains*.

### 1.1. Registros DNS

| Host | Tipo | Valor | Propósito |
|------|------|-------|-----------|
| `maestrovirtual.org` | `A` | `76.76.21.21` | IP anycast de Vercel para el dominio raíz |
| `www.maestrovirtual.org` | `CNAME` | `*.vercel-dns-017.com` | Dominio canónico apuntando a Vercel |

Los registros de correo (verificación de Resend: SPF/DKIM) conviven en la misma zona y no deben eliminarse al tocar el DNS.

### 1.2. Redirecciones

Todas las variantes terminan en una sola URL canónica con HTTPS:

| Petición | Respuesta |
|----------|-----------|
| `http://maestrovirtual.org` | `308` → `https://maestrovirtual.org/` |
| `https://maestrovirtual.org` | `308` → `https://www.maestrovirtual.org/` |
| `http://www.maestrovirtual.org` | `308` → `https://www.maestrovirtual.org/` |
| `https://www.maestrovirtual.org` | `307` → `https://www.maestrovirtual.org/es` (locale por defecto de `next-intl`) |

Las redirecciones de HTTP→HTTPS y de raíz→`www` las hace Vercel a nivel de dominio; no hay reglas en `next.config.ts`.

## 2. HTTPS

| Aspecto | Estado |
|---------|--------|
| Certificado | Let's Encrypt, emitido y **renovado automáticamente** por Vercel |
| Cobertura | Un certificado para `www.maestrovirtual.org` y otro para `maestrovirtual.org` |
| Vigencia actual | Hasta el 25/02/2027 (se renueva solo antes de expirar) |
| HSTS | `strict-transport-security: max-age=63072000` (2 años), enviado por Vercel |
| Contenido mixto | Las imágenes remotas permitidas en `next.config.ts` (`*.supabase.co`) son solo `https` |

No se requiere ninguna acción manual para renovar certificados mientras los registros DNS sigan apuntando a Vercel.

## 3. Verificación (18/12/2026)

```bash
# Redirecciones
for u in http://maestrovirtual.org https://maestrovirtual.org http://www.maestrovirtual.org https://www.maestrovirtual.org; do
  printf "%-36s " $u; curl -s -o /dev/null -w "%{http_code} -> %{redirect_url}\n" $u
done

# Certificado
echo | openssl s_client -servername www.maestrovirtual.org -connect www.maestrovirtual.org:443 2>/dev/null \
  | openssl x509 -noout -issuer -subject -dates

# DNS
dig +short maestrovirtual.org A
dig +short www.maestrovirtual.org
```

Resultado: todas las variantes redirigen a `https://www.maestrovirtual.org/es`, el certificado es válido para ambos hosts y el DNS resuelve a Vercel.
