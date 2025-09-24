# Plan exprés de orden (20–30 min)

> Objetivo: dejar cuenta y repos listos para trabajar sin sustos, con un flujo claro y mínimo mantenimiento.

---

## 1) Identidad y seguridad ✅
- [ ] 2FA activado (app TOTP) y **recovery codes** guardados en 1Password.
- [ ] SSH **ED25519** funcionando (`ssh -T git@github.com`).
- [ ] Passphrase guardada en 1Password.
- [ ] Rama por defecto global en Git: `main`.
- [ ] (Opcional) Email *noreply* para commits (privacidad).

**Comandos útiles**
```bash
# Ver que los repos nuevos usan 'main'
git config --global --get init.defaultBranch

# (Opcional) usar email noreply de GitHub en commits
git config --global user.email "TU_ID+TU_USUARIO@users.noreply.github.com"
