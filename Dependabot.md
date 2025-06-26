# Dependabot

## Change from "weekly" to "monthly" interval

```yml
search:
  github:
    method: code
    query: --owner myorg --filename CODEOWNERS "my-team"
identify:
  - name: Find daily interval
    cmd: |
      rg --hidden 'interval: weekly' -g dependabot.yml
changes:
  - name: Update dependabot schedule
    cmd: sed -i 's/weekly/monthly/g' .github/dependabot.yml
pr:
  github:
    branch: chore/dependabot-monthly-schedule
    title: "ci(dependabot): update interval to monthly"
    body: |
      ## Update dependabot interval
      ### Why?
      - We are getting a lot of these dependabot PRs, and often!
      ### What?
      - Update schedule to monthly interval.
      ### Notes
      - This PR was generated with [multipr](https://github.com/fredrikaverpil/multipr)
```

## Generate `dependabot.yml` based on found lockfile(s)

### Job yaml

```yml
search:
  github:
    method: code
    query: --owner myorg --filename CODEOWNERS "my-team"
identify:
  - name: Find dependabot with directory field
    cmd: |
      rg --hidden 'directory' -g dependabot.yml
changes:
  - name: Generate dependabot.yml
    cmd: python3 ~/code/public/multipr/jobs/dependabot_generate.py --recursive .
```

### Python script

```python
import argparse
import json
import os
import sys

# Map of file indicators to ecosystems
FILE_ECOSYSTEM_MAP: dict[str, str] = {
    # Python ecosystem detection
    "uv.lock": "uv",
    # Go ecosystem detection
    "go.mod": "gomod",  # Only need go.mod, not go.sum
    # Node ecosystem detection
    "package.json": "npm",  # Primary specification file
    # Docker ecosystem detection
    "Dockerfile": "docker",
    "docker-compose.yml": "docker-compose",
    "docker-compose.yaml": "docker-compose",
    # Ruby ecosystem detection
    "Gemfile": "bundler",
    # PHP ecosystem detection
    "composer.json": "composer",
    # Rust ecosystem detection
    "Cargo.toml": "cargo",  # Only need Cargo.toml, not Cargo.lock
    # .NET ecosystem detection
    "packages.config": "nuget",
    "global.json": "dotnet-sdk",
    "Directory.Packages.props": "nuget",
    # Elixir ecosystem detection
    "mix.exs": "mix",
    # Elm ecosystem detection
    "elm.json": "elm",
    # Gradle ecosystem detection
    "build.gradle": "gradle",
    "build.gradle.kts": "gradle",
    # Maven ecosystem detection
    "pom.xml": "maven",
    # Dart/Flutter ecosystem detection
    "pubspec.yaml": "pub",
    # Swift ecosystem detection
    "Package.swift": "swift",
    # Terraform ecosystem detection
    "main.tf": "terraform",
    # Dev containers detection
    "devcontainer.json": "devcontainers",
    ".devcontainer.json": "devcontainers",
    # Git submodule detection
    ".gitmodules": "gitsubmodule",
}


def detect_package_ecosystems(directory: str) -> list[str]:
    """
    Detect all package ecosystems in a directory.
    Returns a list of detected ecosystem names.
    """
    # Set to track unique ecosystems
    found_ecosystems: set[str] = set()

    # Check for each file type
    for filename, ecosystem in FILE_ECOSYSTEM_MAP.items():
        if os.path.exists(os.path.join(directory, filename)):
            found_ecosystems.add(ecosystem)

    return list(found_ecosystems)


def recursively_scan_directories(root_dir: str) -> list[str]:
    """
    Recursively scan directories for dependency files and return directories
    that contain at least one dependency file.
    """
    directories_with_deps = set()

    # Walk in sorted order to ensure consistency
    for dirpath, dirnames, filenames in sorted(os.walk(root_dir)):
        # Sort directories to ensure alphabetical traversal
        dirnames.sort()
        if any(indicator in filenames for indicator in FILE_ECOSYSTEM_MAP.keys()):
            # Convert to relative path if root_dir is not "."
            if root_dir != "." and dirpath.startswith(root_dir):
                rel_path = os.path.relpath(dirpath, os.getcwd())
                directories_with_deps.add(rel_path)
            else:
                directories_with_deps.add(dirpath)

    return sorted(list(directories_with_deps))


def generate_dependabot_config(directory_matrix: dict[str, list[str]]) -> str:
    """
    Generate dependabot.yml configuration based on detected project types
    """
    directories: list[str] = sorted(directory_matrix.get("dir", []))

    # Map directories to ecosystems
    ecosystem_dirs: dict[str, list[str]] = {}

    for directory in directories:
        ecosystems = detect_package_ecosystems(directory)
        for ecosystem in ecosystems:
            if ecosystem not in ecosystem_dirs:
                ecosystem_dirs[ecosystem] = []
            ecosystem_dirs[ecosystem].append(directory)

    # Sort directories within each ecosystem
    for ecosystem in ecosystem_dirs:
        ecosystem_dirs[ecosystem] = sorted(ecosystem_dirs[ecosystem])

    # Build dependabot.yml content
    config = """version: 2

updates:
  - package-ecosystem: github-actions
    directories: ["/"]
    schedule:
      interval: monthly
    groups:
      github-actions:
        patterns: ["*"]
    labels: ["dependencies"]
"""

    # Add ecosystem-specific configurations in alphabetical order (excluding github-actions)
    for ecosystem in sorted(ecosystem_dirs.keys()):
        dirs = ecosystem_dirs[ecosystem]
        # Format directories as an inline array
        quoted_dirs = ", ".join(f'"{d}"' for d in dirs)
        dir_entries = f"    directories: [{quoted_dirs}]"

        config += f"""
  - package-ecosystem: {ecosystem}
{dir_entries}
    schedule:
      interval: monthly
    groups:
      {ecosystem}-minor-patch:
        patterns: ["*"]
        update-types: ["minor", "patch"]
    labels: ["dependencies"]
"""

    return config


def main() -> int:
    parser = argparse.ArgumentParser(
        description="Generate dependabot.yml configuration"
    )

    # Create a mutually exclusive group for different input methods
    input_group = parser.add_mutually_exclusive_group(required=True)

    _ = input_group.add_argument(
        "--matrix",
        help='JSON matrix of directories from find-dirs action (e.g. \'{"dir": ["."]})\'',
        type=str,
    )

    _ = input_group.add_argument(
        "--dirs",
        help="Comma-separated list of directories to scan (e.g. '.,src,packages/app')",
        type=str,
    )

    _ = input_group.add_argument(
        "--recursive",
        help="Recursively scan for dependency files (default: current directory)",
        type=str,
        nargs="?",  # Makes the argument optional
        const=".",  # Default value if flag is provided without a value
        default=None,  # No default - still makes the parent group required
    )

    _ = input_group.add_argument(
        "--stdin",
        action="store_true",
        help="Read directories from stdin (one per line)",
    )

    _ = parser.add_argument(
        "--output",
        default=".github/dependabot.yml",
        help="Output file path (default: .github/dependabot.yml)",
        type=str,
    )

    args: argparse.Namespace = parser.parse_args()

    # Process directories based on input method
    matrix_data: dict[str, list[str]] = {}
    if args.matrix:
        try:
            matrix_data = json.loads(args.matrix)
        except json.JSONDecodeError:
            print("Error: Invalid JSON matrix input", file=sys.stderr)
            return 1
    elif args.dirs:
        dir_list = [d.strip() for d in args.dirs.split(",") if d.strip()]
        matrix_data = {"dir": dir_list}
    elif args.recursive:
        dir_list = recursively_scan_directories(args.recursive)
        matrix_data = {"dir": dir_list}
    elif args.stdin:
        dir_list = [line.strip() for line in sys.stdin if line.strip()]
        matrix_data = {"dir": dir_list}

    # Generate dependabot configuration
    config_content = generate_dependabot_config(matrix_data)

    # Create output directory if it doesn't exist
    output_path: str = args.output
    os.makedirs(os.path.dirname(output_path), exist_ok=True)

    # Write configuration to file
    with open(output_path, "w") as f:
        _ = f.write(config_content)

    print(f"Dependabot configuration generated at {output_path}")
    return 0


if __name__ == "__main__":
    sys.exit(main())
```

