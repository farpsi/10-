# playlistcli 
playlistcli - это cli утилита, которая читает треки из файлов формата .json, применяет к ним фильтры по длительности, жанру и bpm, результат сохраняет. 
предметная область: плейлист
Тип данных на входе: list[dict]
формат файла: .json
## Структура программы:
taskcli/
--- data/
|    |---input.json
|    |---output.json
|    |---app.log
|
---src/
|    |---playlistcli/
|          |--- __init__.py
|          |---fileio.py
|          |---factories/
|                |---__init__.py
|                |---transformers.py
|          |---decorators/
|                |---__init__.py
|                |---tools.py
|          |---analyzers/
|                |---__init__.py
|                |---analyzer.py
|          |---pipeline/
|                |---__init__.py
|                |---processor.py
|
|
--- examples
|
---src
|
---tests/
|    |---__init__.py
|    |---fixtures.py
|    |---test_analyzers.py
|    |---test_decorators.py
|    |---test_factories.py
|    |---test_pipeline.py
---.gitignore
|
---LICENSE
|
---main.py
|
--- README.md
|
--- requirements.txt
