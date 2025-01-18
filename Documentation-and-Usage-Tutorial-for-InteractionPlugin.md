# Enable plugin 启用插件
## 1. After purchasing the plugin, download it from the Epic Games Launcher and install it into Unreal Engine. Create or open a project, go to the Plugins tab, search for "InteractionPlugin", enable the plugin, and then restart the project.
## 购买插件后，从 Epic Games 启动器中下载插件并安装到 UE 中，新建或打开一个项目，打开插件选项卡，搜索InteractionPlugin，启用插件后重启项目
![QQ20250117-203037](https://github.com/user-attachments/assets/968ddd3c-71c9-4f73-9777-70daf20bc838)  

## 2. In the Content Browser settings, check the "Show Plugin Content" option, select the "Maps" folder, open the "InteractionExampleMap" level, and experience the functionality of the plugin.
## 在内容浏览器设置中勾选“显示插件内容”选择“Maps”文件夹，打开“InteractionExampleMap”关卡，体验插件的功能
![QQ20250117-203655](https://github.com/user-attachments/assets/2cbd833d-c8bf-4f75-8dee-36b08c5490c9)  


***

# Use plugin 使用插件
Taking the example of the sample level in the plugin, here are methods and tips for using the plugin:  
插件中的示例关卡举例，以下是使用插件的方法与技巧：

## 1. Activate the interaction detection line 开启交互检测射线
* Open the PlayerController blueprint used for the level and call the "Start Single Line Trace and Wait For Interactable Targets" node in the BeginPlay event, as shown in the figure below:
* 打开关卡使用的PlayerConteroller蓝图，在BeginPlay事件中调用“Start Single Line Trace and Wait For Interactable Targets”节点，如下图：
![QQ20250117-205715](https://github.com/user-attachments/assets/91efbb5a-7091-489d-9d2d-f103702becf1)  


* PS: This blueprint node is a static function, so it can be called from a Pawn or other locations, and does not necessarily need to be called within the PlayerController. Simply pass the PlayerController into the RequestingController parameter. Therefore, it can be dynamically enabled and disabled according to your needs, in order to save resource consumption.
* PS：该蓝图节点是静态方法，因而可以在Pawn或者其他地方调用，并不是必须在PlayerConteroller中调用，只需要将PlayerController传入RequestingController参数便可。因此可以根据您的需要动态的开启与关闭，以节省资源消耗。
* The blueprint node for disabling the interaction detection line is "Destroy," as shown in the figure below:  
关闭交互检测射线的蓝图节点为：“Destroy”，如下图：                           
 ![QQ20250117-211708](https://github.com/user-attachments/assets/5cb7b969-5409-4ece-98d0-47d61860ae44)  


***

## 2. Add an interaction component to the object that requires interaction 给需要交互的物体添加交互组件
* In the component tab of the Actor that requires interaction, search for "InteractionTargetComp" to add the interaction component, as illustrated in the figure below:
* 在交互物Actor的组件选项卡中搜索“InteractionTargetComp”添加交互组件，如下图：
![QQ20250117-213853](https://github.com/user-attachments/assets/d936b981-4010-4798-8873-a08ea699d6f0)  


## 3. Set Interaction Target Component 设置交互目标组件
* Select the details of the "Interaction Target Component", locate the "Option" section, and set the values for the properties "InteractionWidgetClass" and "InteractableActionClassToGrant" (to create blueprints for these two properties, please proceed to [step 3.1](https://github.com/GameFlower-CHN/UE_InteractionPlugin/wiki/Documentation-and-Usage-Tutorial-for-InteractionPlugin/_edit#31-create-interactionwidgetclass-%E5%88%9B%E5%BB%BAinteractionwidgetclass) and [step 3.2](https://github.com/GameFlower-CHN/UE_InteractionPlugin/wiki/Documentation-and-Usage-Tutorial-for-InteractionPlugin/_edit#32-create-interactableactionclasstogrant-%E5%88%9B%E5%BB%BAinteractableactionclasstogrant)).
* 选择“交互目标组件”的细节面板，找到Option选项，设置“InteractionWidgetClass”与“InteractableActionClassToGrant”属性的值（创建这两属性的蓝图请跳转[步骤3.1](https://github.com/GameFlower-CHN/UE_InteractionPlugin/wiki/Documentation-and-Usage-Tutorial-for-InteractionPlugin/_edit#31-create-interactionwidgetclass-%E5%88%9B%E5%BB%BAinteractionwidgetclass)与[步骤3.2](https://github.com/GameFlower-CHN/UE_InteractionPlugin/wiki/Documentation-and-Usage-Tutorial-for-InteractionPlugin/_edit#32-create-interactableactionclasstogrant-%E5%88%9B%E5%BB%BAinteractableactionclasstogrant)）
![QQ20250117-215933](https://github.com/user-attachments/assets/3092bf01-9082-4890-a08e-1b69d4706682)  


* The **"InteractionWidgetClass"** property is: the Widget that is displayed when an interactable object is detected.
* **“InteractionWidgetClass”** 属性是：检测到交互物时显示的Widget。
* The **"InteractableActionClassToGrant"** property is: the blueprint class that is executed when interacting with the interactable object .
* **“InteractableActionClassToGrant”** 属性是：与交互物交互时所执行的蓝图类。
### 3.1 Create InteractionWidgetClass 创建InteractionWidgetClass
* Right-click in the Content Browser, create a Widget Blueprint, and then assign this Blueprint class to the "InteractionWidgetClass" property of the "Interaction Target Component".
* 右键内容浏览器，创建控件蓝图，然后将该蓝图类赋予“交互目标组件”的“InteractionWidgetClass”属性
![QQ20250117-215626](https://github.com/user-attachments/assets/e4d6bd5f-0038-4705-bdd7-42fe5601d15d)  


* Go to the class settings of the Widget Blueprint and implement the "IndicatorWidgetInterface" interface.
* 进入控件蓝图的类设置，实现“IndicatorWidgetInterface”接口
![QQ20250117-221540](https://github.com/user-attachments/assets/598cee8c-a87b-49c3-aa17-2703135e6f8d)  


* After the Widget implements the interface, when the interaction detection ray recognizes an Actor that possesses the "Interaction Target Component," the "Bind Indicator" event will be triggered. The return value of this event can be used to obtain the Option of the interactable object, where all the interaction-related data is stored.
* 当Widget实现接口后，在交互检测射线识别到拥有该“交互目标组件”的Actor时，就会执行“Bind Indicator”事件。该事件的返回值中可以获取到交互物的Option，与交互相关的数据都存储在交互物的Option中。
![132eebf2-a6ff-46c4-8604-d877090b5bec](https://github.com/user-attachments/assets/28257187-63ee-47a2-9a3e-eba54540058c)  


* Design the interaction UI to be displayed in the Widget Designer, and obtain the various values of "Option" through the "Bind Indicator" event. You can then change the values of the interaction UI based on different interactable objects' properties.
* 在Widget设计器中设计需要显示的交互UI，通过“Bind Indicator”事件获取“Option”各项数值，就可以根据属性不同的交互物来改变交互UI的值。
![QQ20250118-104925](https://github.com/user-attachments/assets/737df63e-ddd8-4115-a7ea-477431c40e88)  


### 3.2 Create InteractableActionClassToGrant 创建InteractableActionClassToGrant
* Right-click the Content Browser, create a Blueprint class with "InteractionActionActor" as its parent class, and then assign this Blueprint class to the "InteractableActionClassToGrant" property of the "Interaction Target Component".
* 右键内容浏览器，创建父类为“InteractionActionActor”的蓝图类，然后将该蓝图类赋予“交互目标组件”的“InteractableActionClassToGrant”属性
![QQ20250118-105954](https://github.com/user-attachments/assets/ad22aa68-22d8-4c13-acaf-b0493aa16f4f)  


* Open the newly created Blueprint class for "InteractionActionActor", override the "On Trigger" function, and optionally override the "On Interaction End" function as needed, then convert these functions into events, as shown in the following two diagrams.
* 打开新建的“InteractionActionActor”的蓝图类，重载“On Trigger”函数，以及根据需要重载“On Interaction End”函数，并将函数转换为事件，如下两张图所示：
![QQ20250118-110848](https://github.com/user-attachments/assets/345029c4-e598-48b6-9efa-6e98f80fed17)
![QQ20250118-111059](https://github.com/user-attachments/assets/b325a12c-5485-4c26-a62f-5f16addec4a2)  


* Open the PlayerController Blueprint used by the level.
* 打开关卡所使用的PlayerConteroller蓝图

When the "Trigger Interaction" function is called, it will trigger the "On Trigger" event in the InteractableActionClassToGrant.  
当调用“Trigger Interaction”函数时，就会触发InteractableActionClassToGrant中的“On Trigger”事件  

When the "End Trigger Interaction" function is called, it will trigger the "On Interaction End" event in the InteractableActionClassToGrant.   
当调用“End Trigger Interaction”函数时，就会触发InteractableActionClassToGrant中的“On Interaction End”事件  
![QQ20250118-111841](https://github.com/user-attachments/assets/54fd757c-3e61-4d28-8f86-606e9890b994)
![QQ20250118-114442](https://github.com/user-attachments/assets/48ece92b-aab8-408d-a319-a92b51cbc243)

***


# Modify and extend the InteractionPlugin in C++. 在C++中修改与拓展InteractionPlugin
## 1. Copy the plugin into the project. 将插件拷贝至项目中 
* After installing the plugin into the engine, open the engine directory (the one corresponding to the version you installed it in) and navigate to the Engine\Plugins\Marketplace folder, as shown in the image below:
* 插件安装到引擎后，打开引擎目录（安装在哪个版本就打开哪个版本）进入到 Engine\Plugins\Marketplace 文件夹，如下图：
![QQ20250118-124119](https://github.com/user-attachments/assets/fa09a2db-b185-4dab-9166-154739067569)  


* Copy the "Interactor_[Engine Version Number]" folder into the Plugins folder of your C++ project. If there is no Plugins folder in your project, you need to create one. As shown in the image below:
* 将“Interactor_[引擎版本号]”文件夹复制到类型为C++项目中的Plugins文件夹内，如果项目中没有Plugins文件夹，需要新建一个Plugins文件夹，如下图：
![QQ20250118-124238](https://github.com/user-attachments/assets/1b5c626a-7042-439c-9a16-c135697b00df)  


## 2.Open the project's .sln file with a code editor to modify and extend the plugin code.
## 用代码编辑器打开项目sln文件,就可以对插件代码进行修改与拓展了。
