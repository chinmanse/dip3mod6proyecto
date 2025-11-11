Para construir la imagen del postrges
```bash
docker build . -f compose/postgres/Dockerfile -t postgres_proy
```

Para iniciar el entorno virtual, esto pricipalmente para los ipynb

```bash
python3 -m venv proyecto
```

Entrar en el entorno

```bash
source proyecto/bin/activate
```