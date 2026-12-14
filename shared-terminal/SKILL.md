---
name: shared-terminal
description: Trabajar en el PC del usuario por SSH dentro de una sesión de terminal compartida y visible, ejecutando solo cuando el usuario está mirando y da su «listo».
---

# Shared Terminal

Al necesitar el PC del usuario: el agente crea o revisa la sesión compartida de terminal (por ejemplo, tmux por SSH) y avisa al usuario solo para que se una a la sesión y diga «listo». Sin sesión visible por el usuario no se ejecuta nada.

Reglas:
- Contar los comandos que se van a ejecutar.
- Instalar o borrar programas requiere el OK del usuario; su contraseña nunca se pide ni se guarda.
- Acceso revocable en cualquier momento por el usuario.
