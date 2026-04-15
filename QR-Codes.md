## Format

```
/game?token=UUID
```

---

## Génération

```
crypto.randomUUID()
```

---

## Rolling ID

### DB

```
id       = current
last_id  = previous
```

---

### Validation

```
token == id       → OK
token == last_id  → OK (fallback)
```

---

### Redirection

```
SELECT id WHERE last_id = token
→ redirect vers nouveau token
```

---

## Objectif

```
éviter erreurs pendant refresh QR
```