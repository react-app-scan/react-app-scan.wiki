# Usage

## Options

The following options are available:

- `input_file`: Source code file or directory to generate a component graph for.

- `--timeout <seconds>`: Time limit for testing an entrance.

- `--run-env <path>`: Set the running environment location.

- `--log-base-location <path>`: Specify the base location for logs.

- `-t, --vul-type <type>`: Set the vulnerability type, e.g., 'xss', to be checked.

- `--babel <path>`: Use babel to convert files first.

- `--export <mode>`: Export the graph to CSV files. Can be 'light' or 'all'.

- `--is-jsx-application`: Flag to run a JSX application.

- `--service-entry <path>`: If set, start from the path to register services.

- `--timeout <seconds>`: Time limit for testing an entrance.

- `--package-timeout <seconds>`: Time limit for testing a package.

- `--jsx-package`: Run a JSX package. Default is `True`.

