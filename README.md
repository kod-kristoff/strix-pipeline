## Installation

Strix uses virtuals envs for python version and virtual environment management. To get running:

## Installation of dependencies

1. `uv sync --dev`
2. `cd ..`
3. `git clone git@github.com:spraakbanken/strix-settings-sb.git`
4. cd strix-pipeline
5. Update `settings_dir` in `config.yaml`
6. pip install -e ../strix-config-configurer

## Configuration

Copy config.yaml.example to config.yaml and make your changes. This file will be picked up by
default, but it is also possible to run script with `--config path/to/config.yaml`.

Make sure that the text and settings directories are properly configured:

```yaml
texts_dir: /home/strix/texts
settings_dir: /home/strix/settings
```

## Elasticsearch config

Clone and build plugin, add to ES plugin folder before starting ES.

https://github.com/spraakbanken/strix-elasticsearch
