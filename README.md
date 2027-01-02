```bash
sudo tee /etc/apt/sources.list.d/mul-cps_franka-ros-deb-builder-resolute-lyrical-amd64.sources << "END"
Types: deb
URIs: https://raw.githubusercontent.com/mul-cps/franka-ros-deb-builder/resolute-lyrical-amd64/
Suites: ./
Trusted: yes
Signed-By: /dev/null
END

echo "yaml https://github.com/mul-cps/franka-ros-deb-builder/raw/resolute-lyrical-amd64/local.yaml lyrical" | sudo tee /etc/ros/rosdep/sources.list.d/1-mul-cps_franka-ros-deb-builder-resolute-lyrical-amd64.list
```
