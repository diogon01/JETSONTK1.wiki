**catkin_make** é uma ferramenta de conveniência para construir código em um espaço de trabalho catkin. O catkin_make segue o layout padrão de um espaço de trabalho catkin, conforme descrito no REP-128.[REP-128](http://ros.org/reps/rep-0128.html)
### Uso
Você deve sempre chamar **catkin_make** na raiz do seu espaço de trabalho **catkin**, supondo que seu espaço de trabalho **catkin** está em `~ /catkin_ws`:
```shell
$ cd ~/catkin_ws
$ catkin_make
```
O comando acima irá construir todos os pacotes localizados em `~/catkin_ws/src`. Os comandos equivalentes para fazer isso manualmente seriam:
```shell
$ cd ~/catkin_ws
$ cd src
$ catkin_init_workspace
$ cd ..
$ mkdir build
$ cd build
$ cmake ../src -DCMAKE_INSTALL_PREFIX=../install -DCATKIN_DEVEL_PREFIX=../devel
$ make
```
Se você gostaria de construir pacotes específicos no espaço de trabalho, invoque o seguinte na raiz do seu espaço de trabalho:
```shell
$ catkin_make -DCATKIN_WHITELIST_PACKAGES="pacote1;pacote2;"
```
Se você quiser reverter para a construção de todos os pacotes, faça o seguinte: