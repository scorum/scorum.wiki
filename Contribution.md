### Before creating pull request you should:
1. Prepare testing environment with:
```bash
cd {SRC_ROOT_DIR}/autoscorum
./autoscorum.sh --install
```
3. run tests, with one of the following ways:
* `./runner.sh --target={PATH}` where PATH is absolute path to scorumd bin, or scorumd parent directory, or project build directory
* `./runner.sh --image={IMAGE}` where IMAGE is image name in docker hub(**WARNING** image will be deleted from local docker storage and downloaded from docker hub) 
* `./runner.sh --image={IMAGE} --use-local-image` where IMAGE is image name on your local docker storage
4. If tests are passed - create pull request, else - create an issue
