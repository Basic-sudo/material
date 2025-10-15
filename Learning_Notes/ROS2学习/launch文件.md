# c++实现

- C++实现方式主要有三种：py、xml、yaml
	具体实现流程如下：
	1. 在当前工作空间下创建launch功能包
	2. 如果想通过三种方式实现luanch启动，那么为了方便管理则需要创建三个分别对应的文件夹来编写***py、xml、yaml***文件。
	3. py文件 ：
```python
from launch import LaunchDescription
from launch_ros.actions import Node
         
#封装终端指令相关类--------------
#from launch.actions import ExecuteProcess
#from launch.substitutions import FindExecutable
#参数声明与获取-----------------
#from launch.actions import DeclareLaunchArgument
#from launch.substitutions import LaunchConfiguration
#文件包含相关-------------------
#from launch.actions import IncludeLaunchDescription
#from launch.launch_description_sources import    PythonLaunchDescriptionSource
#分组相关----------------------
#from launch_ros.actions import PushRosNamespace
#from launch.actions import GroupAction
#事件相关----------------------
#from launch.event_handlers import OnProcessStart, OnProcessExit
#from launch.actions import ExecuteProcess, RegisterEventHandler,LogInfo
#获取功能包下share目录路径-------
#from ament_index_python.packages import get_package_share_directory

def generate_launch_description():
    t1 = Node(package="cpp01_topic",executable="demo02_talker_stu",name="t1")
    t2 = Node(package="cpp01_topic",executable="demo03_listener_stu",name="t2")
return LaunchDescription([t1,t2])
```
	
	4. xml文件：
```xml
<launch>
    <node pkg="turtlesim" exec="turtlesim_node" name="t1" />
    <node pkg="turtlesim" exec="turtlesim_node" name="t2" />
</launch>
```
	    
	5. yaml文件：
```yaml
launch:
- node:
    pkg: "turtlesim"
    exec: "turtlesim_node"
    name: "t1"
- node:
    pkg: "turtlesim"
    exec: "turtlesim_node"
    name: "t2"
```
		    
		⑥编辑配置文件
			在CmakeList.txt文件中加入
				install(DIRECTORY launch DESTINATION share/${PROJECT_NAME})
		⑦编译运行：
			ros2 launch 功能包名称 launch文件对应名称

# py文件详细说明

1. 节点设置
```python
t1 = Node(
		packages="",         //功能包名称
		executable="",       //可执行文件名称
		name="",             //节点名称
		namespace="",        //命名空间
		exec_name="",        //设置流程标签
		ros_arguments="",    //为节点传参
		parameters="",       //设置参数
		respawn= Truw/False, //关闭后是否重启
	)
```

- ros_arguments使用：
	ros_argument=["--remap","__ns:=/t1"],
	ros2 run cpp01_topic demo01_talker_stu --ros-args --remap __ns:=/t1
上述ros2 run 指令与ros_arguments配置效果一样
	
- parameter使用：
	1. 方式1：
	```python
	parameters=[{"background_r" : 255,"background_g" : 0,"background_b" : 0}]
	```
	这样就设置好了节点启动后的背景色。
	1. 方式2：
		- 在launch功能包下创建config文件夹，创建yaml文件设置好需要的参数（要开启节点后才能这样创建yaml文件）
		- 输入指令ros2 param dump 节点名（name） --output-dir 创建yaml文件的路径 
		- 考虑优化绝对路径的yaml文件和路径拼接方式下的yaml文件
		- 在CmakeList.txt文件中配置好install语句
		- 注意：在src下创建的任何文件夹都需要安装！！！

2. 指令执行
	launch 中需要执行的命令被封装为了 ***launch.actions.ExecuteProcess*** 对象。
	需求：在 launch 文件中执行 ROS2 命令，以简化部分功能的调用。
	步骤：
	1. 导入包
		```python
		from launch import LaunchDescription
		from launch_ros.actions import Node
		from launch.actions import ExecuteProcess
		from launch.substitutions import FindExecutable
		```

	2. 创建节点对象后继续创建指令对象，ExecuteProess类
		```python
		cmd=ExecuteProess（
			cmd=["指令"],
			output="both",
			shell=Ture
		）
		```
	    - 其中cmd中表示要集成的指令
	    - output表示输出位置，默认是输出到日志，both表示也要输出到终端
	    - shell表示该指令将以shell命令的形式执行

3. 参数设置

	参数设置主要涉及到参数的声明与调用两部分，其中声明被封装为 launch.actions.DeclareLaunchArgument，调用则被封装为 launch.substitutions import LaunchConfiguration。
	
    需求：启动turtlesim_node节点时，可以动态设置背景色。

    - 编写代码架构
	- 导入包文件：from launch.actions import DeclareLaunchArgument
	from launch.substitutions import LaunchConfiguration
	- 创建参数对象：
	```python
		bg_r = DeclareLaunchArgument(name="bg_r",default_value="255")
		bg_g = DeclareLaunchArgument(name="bg_g",default_value="200")
		bg_b = DeclareLaunchArgument(name="bg_b",default_value="100")
	```
    以动态改变初始化界面的值为例，前边的***bg_***是对象名称，***DeclareLaunchArgumen***类就是我们导入的包，用来声明对象；***name***以及其参数是我们在终端动态输入的参数名；***default_value***以及后边的参数代表如果不在终端更改参数那么其输出的默认值就是这个参数。
    - 调用参数：
		```python
		turtle=Node(
		package="turtlesim",
		executable="turtlesim_node",
		parameters=[{"background_r":LaunchConfiguration("bg_r"),
		    "background_g":LaunchConfiguration("bg_g"),
		    "background_b":LaunchConfiguration("bg_b")}]
		)
		```
	- return LaunchDescription([bg_r,bg_b,bg_g,turtle])包含在此函数中。

4. 文件包含
    在 launch 文件中可以包含其他launch文件，需要使用的API为：launch.actions.IncludeLaunchDescription 和 launch.launch_description_sources.PythonLaunchDescriptionSource。
    - 导入头文件
		```python
		import os
		from ament_index_python import get_package_share_directory
		```

	- 创建所要包含的launch文件路径
		```python
		include_launch = IncludeLaunchDescription(
		        launch_description_source= PythonLaunchDescriptionSource(
		            launch_file_path=os.path.join(
		                get_package_share_directory("cpp01_launch"),
		                "launch/py",
		                "py03_args_launch.py"
		            )
		        ),
		        launch_arguments={
		            "bg_r": "200",
		            "bg_g": "100",
		            "bg_b": "70",
		        }.items()
		    )
		```

    - 放入返回值中
		```python
		return LaunchDescription([include_launch])
		```

5. 分组管理
	- 对多个节点分组便于管理
    - 语法:
		```python
		g1 = GroupAction(actions=[PushRosNamespace(namespace="g1"),turtle1,turtle2])
		```
