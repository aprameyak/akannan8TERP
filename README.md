# akannan8TERP

An Express app that stores and lists movies in MongoDB.

## Overview

akannan8TERP is a small Node.js web app. It serves pages with EJS and uses a MongoDB collection named `moviesCollection` to insert, list and clear movie records. The original repository had no description.

## Features

- `/insertMovies` inserts movie records into MongoDB
- `/listMovies` lists the stored movies
- `/clearCollection` drops the collection
- `/getSummary` renders a summary page from an EJS template

## Tech Stack

- **Language:** JavaScript
- **Framework:** Express, EJS
- **Database:** MongoDB
- **Tools:** body-parser, dotenv

## Architecture

`MoviesSystem.js` is the whole server: routes, MongoDB access and the listener. The summary view is `templates/summary.ejs`.

## Getting Started

### Prerequisites

- Node.js and npm
- A MongoDB database

### Installation

```sh
git clone https://github.com/aprameyak/akannan8TERP.git
cd akannan8TERP
npm install
```

### Usage

Set `MONGO_CONNECTION_STRING` in the environment file the script loads, then run:

```sh
node MoviesSystem.js
```

## License

MIT. See [LICENSE](LICENSE).
