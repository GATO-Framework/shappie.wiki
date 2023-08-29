## Development

For local development you'll need to setup a couple of things:
- You'll need your own discord bot token
- You'll need a development database

## Development Database

We use Docker Compose for local development. There is a `docker-compose.override.yml` file that is meant specifically for local deployments because it defines the local database. Docker Compose will automatically use this file unless you explicitly force it not to. This is designed to make development processes as streamlined as possible while purposefully adding a small amount of friction to the production deployment.

In short, you can use Docker Compose to start the application without worrying about the override file, as this we be handled automatically. Typically, we run the application with:
```shell
docker-compose up --build -d
```

### Recreate the Database
```shell
docker-compose stop db
docker-compose rm db
docker volume rm shappie_shappie-db
docker-compose up --build -d db
docker-compose logs db
```

## Architecture

### Tools

Tool functions should return a dictionary with various options:
- `use_llm`: This tells the bot to use the LLM to respond to the message, this requires `context`.
- `context`: Additional context passed to the LLM when responding after a using a tool.
- `conent`: The content of the message if not using an LLM. This is added by the LLM if `use_llm` is `True`.
- `image_url`: Creates an embed using the given image URL. Used for GIFs currently.
- `url`: Creates an embed with the given URL. Used for `when2meet` right now.
