# delivery-templates

Shared CI/CD pipelines. Services call these instead of copying them.

`go-service.yml` runs formatting, static checks, unit tests and a vulnerability
scan. Pull requests also prove the image builds. Merges to `main` publish one
ARM + Intel image to GitHub's registry, tagged by commit, with a signed build record.
Later environments run that same image by digest; nothing is rebuilt.

`quality_gate` takes an optional command that must pass before publishing.

Promotion between environments is not here yet.
