### Enable Kernel Sources
`wget -O enable_kernel_sources.sh http://bit.ly/en_krnl_src`

`bash ./enable_kernel_sources.sh`
### Re-install Package
`sudo apt-get --reinstall install 'ros-*-librealsense'`
### Install the prebuilt ROS Debian packages
`sudo apt-get install 'ros-*-realsense-camera'`
### Launch Camera nodelet
`roslaunch realsense_camera r200_nodelet_default.launch`
### Test the camera preview on rviz
`rosrun rviz rviz -d rviz/realsenseRvizConfiguration1.rviz`