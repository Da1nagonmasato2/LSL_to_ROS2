cmake_minimum_required(VERSION 3.8)
project(lsl)

find_package(ament_cmake REQUIRED)
find_package(rclcpp REQUIRED)
find_package(std_msgs REQUIRED)

# LSL のヘッダとライブラリ
set(LSL_INCLUDE_DIR "/usr/local/include")
set(LSL_LIB "/usr/local/lib/liblsl.so")

include_directories(${LSL_INCLUDE_DIR})

# ノードの追加
add_executable(lsl_node src/lsl_to_ros.cpp)
ament_target_dependencies(lsl_node rclcpp std_msgs)
target_link_libraries(lsl_node ${LSL_LIB})

# インストール
install(TARGETS lsl_node
  DESTINATION lib/${PROJECT_NAME})

ament_package()

