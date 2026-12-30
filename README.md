# Éxodo musical

Compara dos carpetas de música y enseña los discos de la segunda que faltan en la primera, para copiarlos desde una web.

Su sucesor, con Docker y carpeta temporal, es [trasvase_moode_lidarr](https://github.com/volteret4/trasvase_moode_lidarr).

**[Instalación](#instalación)** · **[Uso](#uso)** · [Documentación](https://volteret4.github.io/docs/proyectos/xodo-musical/)

## Instalación

Necesitas Python 3 y las dos carpetas accesibles desde el mismo equipo.

```bash
git clone https://github.com/volteret4/-xodo-musical.git && cd ./-xodo-musical
```

```bash
pip install -r requirements.txt
```

```bash
export COLLECTION_1_PATH=/ruta/a/la/principal COLLECTION_2_PATH=/ruta/a/la/otra
```

## Uso

Escanea las dos colecciones y arranca la web:

```bash
python3 scan.py && python3 app.py
```

Se abre en <http://localhost:5000>. Marca los discos que quieras y cópialos a la colección 1.

**Ojo:** la web también puede borrar discos de cualquiera de las dos colecciones, y los borra del disco duro. No tiene contraseña: no la abras a internet.

`python3 scan.py --musicbrainz` completa además los datos con MusicBrainz (una consulta por segundo).
