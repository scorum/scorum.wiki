### Before creating pull request you should:
1. [Build project with docker](https://github.com/scorum/scorum/blob/develop/doc/building.md#building-under-docker)
1. Prepare testing environment with:
```bash
cd {SRC_ROOT_DIR}/autoscorum
./autoscorum.sh --install
```
3. Run tests:
```bash
./runner.sh --image={IMAGE} --use-local-image {py_test_args_if_nedded}
``` 
where IMAGE is image name on your local docker storage.
[Other ways to run](https://github.com/scorum/autoscorum/blob/develop/README.md#ways-to-run-tests)

4. If tests are passed - create pull request, else - create an issue
