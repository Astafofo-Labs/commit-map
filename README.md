# commit-map

Explore Git history JSON or a public GitHub repository as a timeline and activity map.

## Features

- Import git log JSON
- optional unauthenticated public GitHub API
- timeline
- contributor counts
- activity heatmap.

## Requirements

Modern browser; internet only for optional public GitHub lookup; Node/npm for TypeScript.

## Installation

```sh
npm install
npm run dev
```

## Usage

```sh
Import a JSON array with `date` and `message` fields, plus optional `author` and `sha` fields. For example:
```

```json
[
  {
    "sha": "abc1234",
    "author": "Contributor",
    "date": "2025-01-15T12:00:00Z",
    "message": "Describe a change"
  }
]
```

Or enter a public GitHub owner/repository. The unauthenticated lookup displays up to 100 recent commits and may be rate-limited.

## License

MIT. See [LICENSE](LICENSE).

## Author

Astafofo Labs: [GitHub](https://github.com/astafofo-labs)
