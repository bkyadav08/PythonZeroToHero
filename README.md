# PythonZeroToHero

Jupyter notebooks for learning Python from the basics up to classes and small projects. Work through the folders in order.

| Folder | Notebooks |
|---|---|
| `01_basics` | Numbers and arithmetic, booleans and comparisons, string formatting, user input, `hello_world.py` |
| `02_data_structures` | Lists, dictionaries, list comprehension |
| `03_control_flow` | if/elif/else, for loops, while/break/continue/pass, useful operators (`range`, `enumerate`, `zip`, `in`, `min`/`max`, `random`) |
| `04_functions` | Functions, functions with logic, tuple unpacking, `*args`/`**kwargs`, lambda/map/filter, scope |
| `05_oop` | Classes, attributes and methods; inheritance and polymorphism |
| `06_file_io` | Reading files; writing and appending to files |
| `07_projects` | Three-cup guessing game, search algorithms (binary search) |

## Running

```bash
pip install notebook
jupyter notebook
```

Open a notebook and run the cells from top to bottom. `01_basics/04_user_input.ipynb` and `07_projects/01_guessing_game.ipynb` use `input()`, so type an answer when prompted.

The file I/O notebooks create `myfile.txt`, `my_new_file.txt` and `newfilecreated.txt` next to the notebook; these are ignored by git.

Run the script with:

```bash
python 01_basics/hello_world.py
```
