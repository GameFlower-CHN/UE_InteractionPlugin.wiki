# 启用插件
## 1. 购买插件后，从 Epic Games 启动器中下载插件并安装到 UE 中，新建或打开一个项目，打开插件选项卡，搜索InteractionPlugin，启用插件后重启项目
![QQ20250117-201753](https://github.com/user-attachments/assets/8ca01ad1-a1a9-43c6-9baf-c9647a2da688)

## 2. 在内容浏览器设置中勾选“显示插件内容”选择“Maps”文件夹，打开“InteractionExampleMap”关卡，体验插件的功能
![QQ20250117-203523](https://github.com/user-attachments/assets/c07baf91-ba6f-4c29-b170-b757cd4bcffa)


***

# 使用插件
以我示例关卡举例，以下是使用插件的方法与技巧：

## 1.开启交互检测射线
* 打开关卡使用的PlayerConteroller蓝图，在BeginPlay事件中调用“Start Single Line Trace and Wait For Interactable Targets”节点，如下图：
![QQ20250117-205715](https://github.com/user-attachments/assets/91efbb5a-7091-489d-9d2d-f103702becf1)
* PS：该蓝图节点是静态方法，因而可以在Pawn或者其他地方调用，并不是必须在PlayerConteroller中调用，只需要将PlayerController传入RequestingController参数便可。因此可以根据您的需要动态的开启与关闭，以节省资源消耗。
* 关闭交互检测射线的蓝图节点为：“Destroy”，如下图：                           
 ![QQ20250117-211708](https://github.com/user-attachments/assets/5cb7b969-5409-4ece-98d0-47d61860ae44)


***

## 2. 给需要交互的物体添加交互组件
* 在交互物Actor的组件选项卡中搜索“InteractionTargetComp”添加交互组件，如下图：
![QQ20250117-213853](https://github.com/user-attachments/assets/d936b981-4010-4798-8873-a08ea699d6f0)

## 3.设置交互目标组件
* 选择“交互目标组件”的细节面板，找到Option选项，设置“InteractionWidgetClass”与“InteractableActionClassToGrant”属性的值（创建这两属性的蓝图请跳转[步骤3.1](https://github.com/GameFlower-CHN/UE_InteractionPlugin/wiki/%E6%8F%92%E4%BB%B6%E7%9A%84%E4%B8%80%E8%88%AC%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B/_edit#31%E5%88%9B%E5%BB%BAinteractionwidgetclass)与[步骤3.2](https://github.com/GameFlower-CHN/UE_InteractionPlugin/wiki/InteractionPlugin%E7%9A%84%E8%AF%B4%E6%98%8E%E4%B8%8E%E4%BD%BF%E7%94%A8%E6%95%99%E7%A8%8B/_edit#32%E5%88%9B%E5%BB%BAinteractableactionclasstogrant)）
![QQ20250117-215933](https://github.com/user-attachments/assets/3092bf01-9082-4890-a08e-1b69d4706682)

* **InteractionWidgetClass**属性是：检测到交互物时显示的Widget。
* **InteractableActionClassToGrant**属性是：与交互物交互时所执行的蓝图类。
### 3.1创建InteractionWidgetClass
* 右键内容浏览器，创建控件蓝图，然后将该蓝图类赋予“交互目标组件”的“InteractionWidgetClass”属性
![QQ20250117-215626](https://github.com/user-attachments/assets/e4d6bd5f-0038-4705-bdd7-42fe5601d15d)
* 进入控件蓝图的类设置，实现“IndicatorWidgetInterface”接口
![QQ20250117-221540](https://github.com/user-attachments/assets/598cee8c-a87b-49c3-aa17-2703135e6f8d)
* 当Widget实现了接口，在交互检测射线识别到拥有该“交互目标组件”的Actor时，就会执行“Bind Indicator”事件。该事件的返回值中可以获取到交互物的Option，与交互相关的数据都存储在交互物的Option中。
![132eebf2-a6ff-46c4-8604-d877090b5bec](https://github.com/user-attachments/assets/28257187-63ee-47a2-9a3e-eba54540058c)
* 在Widget设计器中设计需要显示的交互UI，通过“Bind Indicator”事件获取“Option”各项数值，就可以根据属性不同的交互物来改变交互UI的值。
![QQ20250118-104925](https://github.com/user-attachments/assets/737df63e-ddd8-4115-a7ea-477431c40e88)
### 3.2创建InteractableActionClassToGrant
* 右键内容浏览器，创建父类为“InteractionActionActor”的蓝图类，然后将该蓝图类赋予“交互目标组件”的“InteractableActionClassToGrant”属性
![QQ20250118-105954](https://github.com/user-attachments/assets/ad22aa68-22d8-4c13-acaf-b0493aa16f4f)
* 打开新建的“InteractionActionActor”的蓝图类，重载“On Trigger”函数，以及根据需要重载“On Interaction End”函数，并将函数转换为事件，如下两张图所示：
![QQ20250118-110848](https://github.com/user-attachments/assets/345029c4-e598-48b6-9efa-6e98f80fed17)
![QQ20250118-111059](https://github.com/user-attachments/assets/b325a12c-5485-4c26-a62f-5f16addec4a2)
* 打开关卡所使用的PlayerConteroller蓝图                                                                            
当调用“Trigger Interaction”函数时，就会触发InteractableActionClassToGrant中的“On Trigger”事件                     
当调用“End Trigger Interaction”函数时，就会触发InteractableActionClassToGrant中的“On Interaction End”事件                   
![QQ20250118-111841](https://github.com/user-attachments/assets/54fd757c-3e61-4d28-8f86-606e9890b994)
![QQ20250118-114442](https://github.com/user-attachments/assets/48ece92b-aab8-408d-a319-a92b51cbc243)


# 修改插件C++源码

***
，打开工程文件的目录右击工程文件（这个是要将插件拷贝到工程中），点击grenXXXXXX生成工程文件，（需要测试能否直接打开，蓝图工程是如何打开），直接在引擎中使用插件是否可以行，插件能否直接生成二进制文件和中间文件？
第一种情况，在引擎中使用插件，创建工程后打开工程，选择插件，搜索InteractionPlugin，将插件勾选，并重启引擎。
第二种情况，需要复制到项目中使用，这样就能直接修改插件源码，复制到工程中使用时，（是否需要右键生成，待测试），右键工程项目生成，在打开项目时，插件应该是会自动启用的，若在复制插件在工程中之前，就已经打开了工程，则重启工程，若所有步骤都完成后都没哟氡插件，则用代码编辑器（Rider/VS等）打开C++工程，找到Interaction.XXXX文件，查看插件是否已经启用，然后编译运行。若执行以上步骤后，还未能成功启用插件，请前往[xxx](test)发出问题讨论，我会协助你解决这个问题。
插件更新
从Epic Games lunch中更新
若您将代码复制到工程中使用时，请将工程中Plugins文件夹下的InteractionPlugin文件删除，拷贝引擎-Plugins-市场（makxxx）-InteractionPlugin文件到工程目录中的Plugins文件夹下。