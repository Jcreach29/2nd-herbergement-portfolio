# Déploiment local du portfolio de Lucas Maritn

## Supression d'une ancienne image
```
docker image rm -f portfolio-luacs-martin:1.0
```
## Construction
```bash
docker build -t portfolio-lucas-martin:1.0 . 