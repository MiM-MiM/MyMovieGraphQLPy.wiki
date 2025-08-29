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
See [wiki/Usage](Usage)

# Atrributions

All metadata fetched from the following providers is to be used and creditted following their respective TOS.

## Internet Movie Database (IMDb)

<center><a href="https://imdb.com/"><img src="imdb.svg" alt="IMDb Logo" title="IMDb" height="60"/></a></center>

### API Documentation

Unofficial documentation can be found at [wiki/API-Overview](API-Overview).

### Notes

Metadata provided by IMDb. Please consider [adding missing information](https://help.imdb.com/article/contribution/contribution-information/adding-new-data/G6BXD2JFDCCETUF4).

This interface is provided free of charge and is not intended to be used for commercial and/or for profit projects. If you wish to use this implementation for that, you must comply with IMDb's terms for gaining access for that type. [Getting Commercial/Paid API Access](https://developer.imdb.com/documentation/api-documentation/getting-access/?ref_=up_next)
