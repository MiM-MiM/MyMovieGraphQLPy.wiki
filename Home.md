MyMovieGraphQL is a Python3.10 implementation to fetch data from IMDb via their GraphQL interface.

See the [usage](https://github.com/MiM-MiM/MyMovieGraphQLPy/wiki/Usage) wiki for some examples.

## Features
- Uses a `json` file created from introspecting the types.
- Creates a `limited` version that avoids cyclicle query generation
- Uses arguments in the query generation, allowing the same query to work for multiple variables, caching of the generated query to be added.
- `Name` and `Title` search have been abstracted.

# Installation
MyMovieGraphQL is configured as a python module. It is suggested to create a [venv](https://docs.python.org/3/library/venv.html) first.

```bash
# Activate venv first if used.
# Navigate to cloned folder, `cd MyMovieGraphQLPy`
python3 -m pip install .
# You may need to use editable mode
python -m pip install -e .
```

# Usage
See [wiki/Usage](Usage) for package usage examples.

## CLI Usage
You can run the package as a module to use a small CLI that wraps common
operations (fetch by ID, search, update, etc.). The commands print JSON to
stdout so you can pipe or redirect the output as needed.

### Examples:

Fetch a title by ID and save to a file:
```bash
python -m MyMovieGraphQL getByID tt0012345
```

Perform a main search (both titles and names) and pretty-print the result:
```bash
python -m MyMovieGraphQL search "Billy Madison"
```

Search titles only (advanced title search):
```bash
python -m MyMovieGraphQL titleSearch "Billy Madison" sortBy=RUNTIME sortOrder=DESC limit=10
```

Search names only (advanced name search):
```bash
python -m MyMovieGraphQL nameSearch "Nicolas Cage" gender=male
```

Fetch by ID and then update to retrieve additional fields (reads JSON from stdin):
```bash
python -m MyMovieGraphQL getByID tt0012345 | python -m MyMovieGraphQL update akas
```
Can use partial data, type and ID are required.
```
echo '{ "__typename": "Title", "id": "tt0012345"}' | python -m MyMovieGraphQL update akas
```

Environment variables that affect CLI behavior:

- `MYMOVIEGRAPHQL_COUNTRY`: Country header used in API calls (default `US`).
- `MYMOVIEGRAPHQL_LANGUAGE`: Language header used in API calls (default `en`).
- `MYMOVIEGRAPHQL_INDENT`: JSON indent level for printed output (default `2`; set to `0` to disable pretty printing).
- `MYMOVIEGRAPHQL_LOGLEVEL`: Logging level (e.g., `DEBUG`, `INFO`, `WARNING`).

Notes:
- CLI commands accept additional arguments as `key=value` pairs which are
  coerced to the target function's parameter types where possible.
- Use `python -m MyMovieGraphQL help` to print the built-in help text with
  examples and available commands.

# Atrributions

All metadata fetched from the following providers is to be used and creditted following their respective TOS.

## Internet Movie Database (IMDb)

<center><a href="https://imdb.com/"><img src="imdb.svg" alt="IMDb Logo" title="IMDb" height="60"/></a></center>

### API Documentation

Unofficial documentation can be found at [wiki/API-Overview](API-Overview).

### Notes

Metadata provided by IMDb. Please consider [adding missing information](https://help.imdb.com/article/contribution/contribution-information/adding-new-data/G6BXD2JFDCCETUF4).

This interface is provided free of charge and is not intended to be used for commercial and/or for profit projects. If you wish to use this implementation for that, you must comply with IMDb's terms for gaining access for that type. [Getting Commercial/Paid API Access](https://developer.imdb.com/documentation/api-documentation/getting-access/?ref_=up_next)
