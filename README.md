# awesome-console

A small Bash CLI for discovering and running console-friendly web services from the terminal.

The command ships with a registry of services grouped by category, supports direct execution by slug, and includes an interactive `fzf` picker.

## Installation

Clone the repository and put `awesome-console` somewhere on your `PATH`:

```sh
git clone https://github.com/jwickers/awesome-console.git
cd awesome-console
chmod +x awesome-console
sudo install -m 0755 awesome-console /usr/local/bin/awesome-console
```

You can also run it directly from the repository:

```sh
./awesome-console help
```

## Usage

```sh
awesome-console list
awesome-console list weather
awesome-console categories
awesome-console run weather-wttr
awesome-console fzf
```

## Commands

- `list [category]`: list services, optionally filtered by category slug.
- `categories`: list available categories and their slugs.
- `run <name>`: run a service by its slug.
- `fzf`: pick and run a service interactively. Requires `fzf`.
- `init <bash|zsh|fish>`: print shell completions.
- `help`: show usage.

## Shell Completions

```sh
source <(awesome-console init bash)
source <(awesome-console init zsh)
awesome-console init fish > ~/.config/fish/completions/awesome-console.fish
```

## Safety

`awesome-console run` and `awesome-console fzf` execute the selected registry command in your shell. Review commands before running services you do not trust, especially entries that pipe downloaded content to an interpreter.

## Attribution

The service registry is based on [chubin/awesome-console-services](https://github.com/chubin/awesome-console-services), a curated list of console services maintained by Igor Chubin and contributors. That upstream project is licensed under the MIT License.

## License

MIT. See [LICENSE](LICENSE).
