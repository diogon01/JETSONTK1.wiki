Você precisa ter um [espaço de trabalho catkin](https://github.com/diogon01/JETSONTK1/wiki/2.2-ROS-Criando-um-espa%C3%A7o-de-trabalho-Catkin) configurado. Se não, siga as instruções do link acima, você pode ir para a página do github para o seu pacote.

Abra o terminal e navegue até a pasta src no seu espaço de trabalho catkin:
```shell
cd ~/catkin_ws/src
```
Em seguida, clone o repositório usando:
```shell
git clone -b <branch> <address>
```
Por exemplo, se você estiver procurando executá-lo em ros-indigo, seu comando poderia se parecer com:
```shell
git clone -b indigo https://github.com/ros-perception/image_pipeline.git
```
Depois de concluído, faça o seguinte:
```shell
cd ~/catkin_ws 
catkin_make
```