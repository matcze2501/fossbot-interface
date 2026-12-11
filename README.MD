# FOSSBot Interface
Interfejs sterowania robotem FOSSBot w ROS 2 Jazzy i Pythonie.
## Wymagania
Ubuntu 24.04 (WSL 2 z WSLg), Docker, Docker Compose i Git.
## Instalacja
W terminalu WSL (pomiń budowanie, jeśli obraz już istnieje):
```bash
cd ~
git clone https://github.com/LRMPUT/FOSSBotEduSim.git
cd FOSSBotEduSim
bash build_image.sh
```
Sklonuj paczkę projektu (podstaw swój login GitHub):
```bash
git clone https://github.com/TWOJ_LOGIN/fossbot-interface.git \
 ws_fossbot/src/fossbot_interface
```
## Tryb deweloperski
### Uruchomienie symulatora
W WSL, w katalogu `~/FOSSBotEduSim`:
```bash
docker run -it --rm --name ros2_fossbot_edu \
 --network host --ipc host -e DISPLAY="$DISPLAY" \
 -e QT_QPA_PLATFORM=xcb -e QT_X11_NO_MITSHM=1 \
 -e LIBGL_ALWAYS_SOFTWARE=1 \
 -v /mnt/wslg/.X11-unix:/tmp/.X11-unix:ro \
 -v /mnt/wslg:/mnt/wslg \
 -v "$PWD/ws_fossbot:/fossbot_ros2/ws_fossbot" \
 -w /fossbot_ros2/ws_fossbot ros2_fossbot_edu bash
```
W kontenerze:
```bash
source /opt/ros/jazzy/setup.bash
colcon build --executor sequential
source install/setup.bash
ros2 launch fossbot_educational_description \
 single.launch.py world:=simple_shapes.sdf
```
