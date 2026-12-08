# wait-for-pypi-version

GitHub Action that waits until a specific version of a package is available on
[PyPI](https://pypi.org) or [TestPyPI](https://test.pypi.org) and downloads its
wheel, so that a freshly published release can be installed and tested in the
same workflow.

## Why

Right after an upload, PyPI's CDN can serve inconsistent answers for a while:

* the JSON API (`/pypi/<package>/json`) may already list the new version while
  the simple index (`/simple/<package>/`) used by `pip` does not;
* even after `pip` has found the new version once, the next `pip` request a few
  seconds later can reach a different cache server and get a stale index page,
  so `pip install <package>==<version>` fails with
  "No matching distribution found".

Waiting a fixed time does not reliably help. This action therefore

1. polls the JSON API until the version is listed with files,
2. retries `pip download --no-deps --no-cache-dir --only-binary :all:` from the
   simple index until the wheel can be downloaded, and
3. returns the path of the downloaded wheel as the `wheel` output.

Install that file instead of resolving the version from the index again. The
wheel still comes from PyPI/TestPyPI, so you test exactly what was published.

## Usage

```yaml
jobs:
  test-deployed:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/setup-python@v7
        with:
          python-version: "3.14"

      - name: Wait for version and download wheel from TestPyPI
        id: wait
        uses: Becksteinlab/wait-for-pypi-version@v1
        with:
          repository: testpypi
          package: mypackage
          version: "1.2.3"

      - name: Install wheel downloaded from TestPyPI
        run: |
          python -m pip install --upgrade pip
          pip install "${{ steps.wait.outputs.wheel }}[test]"
```

Dependencies (and extras such as `[test]`) are resolved from the default index,
i.e., PyPI, also when the wheel itself came from TestPyPI.

A Python interpreter must be available on the runner (e.g., via
`actions/setup-python`). The action installs `requests` and `packaging` into it.

## Inputs

| Input          | Required | Default | Description                                  |
|----------------|----------|---------|----------------------------------------------|
| `repository`   | yes      |         | `pypi` or `testpypi`                         |
| `package`      | yes      |         | Package name                                 |
| `version`      | yes      |         | Version to wait for                          |
| `max_attempts` | no       | `30`    | Maximum attempts, for each of the two checks |
| `wait_seconds` | no       | `10`    | Seconds to wait between attempts             |

## Outputs

| Output  | Description                                         |
|---------|-----------------------------------------------------|
| `wheel` | Path to the wheel downloaded from PyPI or TestPyPI  |

The wheel is stored under `$RUNNER_TEMP/wait-for-pypi-version/<repository>/`.

## Limitations

* Only wheels are downloaded (`--only-binary :all:`); packages that publish
  only an sdist are not supported.
* `pip download` selects the wheel matching the runner's platform and Python
  version.

## Versioning

Pin the action to the moving major tag `@v1`, or to a full release tag such as
`@v1.0.0`.

Maintainers publish releases as annotated tags `vX.Y.Z`. After CI is green on
the release commit, the major tag (`v1`) is moved to the same commit so
consumers on `@v1` pick up compatible updates without changing their workflows.

## License

MIT, see [LICENSE](LICENSE).

The action was originally developed for the deployment workflow of
[imdclient](https://github.com/Becksteinlab/imdclient).
