# cmake_learn

## 通用第一步

```Cmake
#指定项目所需cmake的最小版本
cmake_minimum_required(VERSION 3.23)

#指定项目名称和版本号，后续可用NAME_VERSION, NAME_MAJOR_VERSION, NAME_MINOR_VERSION关键词代表版本号
project(MyCmakeExercise VERSION 1.0)
```
## 生成和添加链接库

1. 在库文件夹中创建CMakeLists.txt文件
2. 编写cmakelists
```cmake
add_library(hello_world hello_world.cpp hello_world.h)
```
3. 顶层cmakelists文件中添加链接库
```cmake
add_subdirectory(hello_world)
target_link_libraries(MyCmakeExercise PUBLIC hello_world)
target_include_directories(MyCmakeExercise PUBLIC ${PROJECT_SOURCE_DIR}/hello_world)
```
4. 
## 代码获取配置参数

```Cmake
configure_file(ProjectNameConfig.h.in ProjectNameConfig.h）
```

```cpp
#ProjectNameConfig.h.in文件定义
#调用参数可用@PARAMNAME@或者${PARAMNAME},加引号应对PARAMNAME中有空格的情况
#define MY_CMAKE_EXERCISE_VERSION "@PROJECT_VERSION@"
#define MY_CMAKE_EXERCISE_MAJOR_VERSION "@PROJECT_VERSION_MAJOR@"
#define MY_CMAKE_EXERCISE_MINOR_VERSION "@PROJECT_VERSION_MINOR@"

#camkedefine只有当PARAMNAME有定义，且定义不为0，False，OFF时才会定义，因此可以用来在编译配置阶段觉得程序运行参数或者版本
#cmakedefine USE_HELLO_WORLD @USE_HELLO_WORLD@

```
例如，cmakelists文件中根据配置参数选择不同的生成构建方式
```Cmake
if(USE_HELLO_WORLD)
    message(STATUS USE_HELLO_WORLD="${USE_HELLO_WORLD}")    
    add_subdirectory(hello_world)
    list(APPEND EXTRA_LIBS hello_world)
    list(APPEND EXTRA_INCLUDES ${PROJECT_SOURCE_DIR}/hello_world)
endif()
```
cpp文件中根据cmakedefine是否定义参数选择不同的程序运行方式
```cpp
#ifdef USE_HELLO_WORLD
#include "hello_world.h"
#endif

#ifdef USE_HELLO_WORLD
    std::cout << "using hello_world.cpp: " << get_hello_world_message() << std::endl;
#else
```

## 为生成的库添加使用依赖（即不必手动添加头文件）

修改库文件夹的cmakelists

添加以下代码

```camke
# ${CMAKE_CURRENT_SOURCE_DIR}/hello_world
# 如果在同一个CMake项目中多次调用project()命令
# (例如在子目录中重新定义项目），那么PROJECT_SOURCE_DIR
# 会指向最近一次调用的项目源目录。
target_include_directories(hello_world INTERFACE
                            "${CMAKE_CURRENT_SOURCE_DIR}")
```
INTERFACE，PUBLICE，PRIVATE的区别   
PUBLICE表示当前目标和使用当前库的其他目标都要用   
INTERFACE表示只有使用当前库的目标要用   
PRIVATE表示只有当前目标要用   

## 接口库设置C++标准

顶层cmakelists文件添加如下代码
```cmake
创建一个虚拟库
add_library(tutorial_compiler_flags INTERFACE)
虚拟库添加特性
target_compile_features(tutorial_compiler_flags INTERFACE cxx_std_11)
target_link_libraries(MyCmakeExercise PUBLIC tutorial_compiler_flags)
```
hello_world库文件中同样添加cxx标准
```cmake
target_link_libraries(hello_world PUBLIC tutorial_compiler_flags)
```

## 生成器表达式

### $<condition:str>
如果condition为1，则替换为str，否则为空
message为配置阶段起作用，因此无法输出生成器表达式的结果
利用add_custom_target()
```cmake
add_custom_target(ged COMMAND ${CMAKE_COMMAND} -E echo "$<1:hello>"
```
配置后，命令行构建
```cli
make ged
```
结果
```cli
hello
```

### $<COMPILE_LANG_AND_ID:language,compiler_id>

### 练习
```cmake
# 设置编译器选项
set(GCC_like_cxx $<COMPILE_LANG_AND_ID:CXX,GUN,Clang>
set(MSVC_cxx $<COMPILE_LANG_AND_ID:CXX,MSVC>
# 向interface库tutorial_compiler_flags中添加编译选项警告
target_compile_options(tutorial_compiler_flags INTERFACE
                        "$<${GCC_like_cxx}:-Wall;...>"
                        "$<${MSVC_cxx}:-W3>"
```

## 安装
### 安装目标
将项目目标安装到bin文件夹下
```cmake
install(TARGETS MyCmakeExercise DESTINATION bin)
#默认安装文件位置为C:/Program Files (x86)/ProjectName/
```
然后cli在build文件夹下执行
```cli
cmake --install .
#手动指定安装路径
cmake --install . --prefix=
```
### 安装库
库文件夹下修改cmakelists文件
```cmake
# 创建变量为需要安装的库的名称
set(installable_libs hello_world tutorial_compiler_flags)
install(TARGETS installable_libs DESTINATION lib)
```
### 安装头文件
库文件夹下修改cmakelists文件
```camke
install(FILES hello_world.h DESTINATION include)
```
安装ProjectNameConfig.h文件到include目录
顶层cmakelists文件修改
```camke
#注意ProjectNameConfig.h在配置后才有，位置在build文件夹下
install(FILES ${PROJECT_BINARY_DIR}/ProjectNameConfig.h DESTINATION include)
```
##添加自定义命令及用自定义命令生成文件












