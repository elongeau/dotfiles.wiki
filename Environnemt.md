En __shell__ je peux trouver le système sur lequel je suis avec `uname`, et avec ceci : 

```bash
[[ $(uname) == *"CYGWIN"* ]] && echo "cyg" || echo "other"
```

je peux créer des variables en fonction

la notation `*"CYGWIN"*` signifie que la chaîne doit contenir _CYGWIN_.