# Supprimer des branches distantes de git

```bash
for branch in $(gb -r | grep -v master); # filtrer ici
do
  branch_name = $(sed -r "s/.*\/(.*)/\1/g" <<< $branch); # extraire le nom de la branche
  git push origin --delete $branch_name; 
done
```

