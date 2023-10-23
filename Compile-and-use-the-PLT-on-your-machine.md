# Welcome to the **PLT wiki**!

Follow this steps to import and start to use the project! 💻

## Clone the project
```bash
git clone https://github.com/Erwan-BR/plt.git
```
## Open the project
```bash
$ cd plt
```
## Create and open a build folder
```bash
$ mkdir build
$ cd build
```
### Install dependencies
```bash
$ sudo apt install cmake
```
### Compile the project
```bash
$ cmake ..
$ make
$ make code-coverage
```
### Compile unit tests
```bash
$ chmod +x run_test.sh
$ ./run_test.sh
```
### See the code coverage
```bash
$ firefox code-coverage/index.html
```