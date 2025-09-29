cmake_minimum_required(VERSION 3.8)
project(fetch_teleop)

if(CMAKE_COMPILER_IS_GNUCXX OR CMAKE_CXX_COMPILER_ID MATCHES "Clang")
  add_compile_options(-Wall -Wextra -Wpedantic)
endif()

# find dependencies
find_package(ament_cmake REQUIRED)
find_package(control_msgs REQUIRED)
find_package(geometry_msgs REQUIRED)
find_package(nav_msgs REQUIRED)
find_package(rclcpp REQUIRED)
find_package(sensor_msgs REQUIRED)
find_package(rclcpp_action REQUIRED)
find_package(Boost REQUIRED)

if(BUILD_TESTING)
  find_package(ament_lint_auto REQUIRED)
  ament_lint_auto_find_test_dependencies()
endif()

add_executable(joystick_teleop src/joystick_teleop.cpp)
ament_target_dependencies(${PROJECT_NAME}
"rclcpp" "rclcpp_action" "nav_msgs" "geometry_msgs" "control_msgs" "sensor_msgs" "Boost")

install(
  DIRECTORY mesh
  DESTINATION share/${PROJECT_NAME}
)

install(
  PROGRAMS scripts/tuck_arm.py
  DESTINATION lib/${PROJECT_NAME}
)

install(
  TARGETS joystick_teleop
  DESTINATION lib/${PROJECT_NAME}
)

ament_package()
