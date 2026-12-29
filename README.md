# API and Backend Exercises

Self-paced exercises from The Tech Academy's AI Software Developer program on working with web APIs in Python.

| Folder | What it does |
| --- | --- |
| `connexion_api_challenge` | A REST API built with Connexion from an OpenAPI 3.0 spec, with Swagger UI docs. It fetches a post by ID from the JSONPlaceholder test API |
| `flask_challenge` | A basic Flask app that serves an HTML page |
| `requests_challenge` | Fetches posts from JSONPlaceholder with `requests` and prints the first five |
| `yaml_challenge` | Reads a YAML config file with PyYAML |
| `cURL_challenge` | Web pages saved from the command line with `curl` |

I also tested GET, POST, PUT and DELETE requests against JSONPlaceholder in Postman.

## Running the exercises

Needs Python 3 with `flask`, `connexion[swagger-ui]`, `requests` and `pyyaml`.

```bash
python requests_challenge/fetch_posts.py
python yaml_challenge/read_yaml.py

cd connexion_api_challenge
python app.py
```

With the Connexion app running, the API docs are at `http://localhost:5000/ui`.
