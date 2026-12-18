# 《少女终末旅行》开篇最小场景（第 1 话：地下暗层通道）建模与美术参考图集

本参考图集专为**第 1 话《星空》开篇场景（地下暗层管道巨构通道 + Kettenkrad 驻车/行驶）**的 3D 建模与美术风格微调（Look-Dev）整理，涵盖**官方基准设定**、**民间 3D 二创多风格对照**与**现实机械结构实拍**三大模块。

> [!IMPORTANT]
> **官方动画标准配色与涂装校对（建模贴图必看）**：
> 1. **车身颜色与编号**：Kettenkrad 在官方彩色设定中采用二战德军**做旧暗沙黄色（Dunkelgelb / 卡其黄褐）**而非军绿色；前叉侧面与车身两侧均印有黑色 **`-+.-066`** 编号。
> 2. **钢盔与臂章差异**：**千户**佩戴素面深铁灰色英式 Brodie 碟形钢盔（盔面无图案，左臂大衣袖上有白色 `+.` 十字标）；**尤莉**佩戴德式改型钢盔（**盔体正前方印有白色 `+.` 十字标**），且只有尤莉的防寒大衣在领口、袖口与下摆带有一圈**灰白色羊羔绒翻边**。

---

## 一、 官方场景空间、管网结构与光影基准

### 1. 核心全景构图与车体装载基准（官方主视觉图 Key Visual）
这张官方主视觉图几乎 1:1 呈现了该最小场景的**空间纵深、管网排布、局部顶光氛围以及车辆改装满载状态**，建议作为环境与载具整合的第一基准图：

![官方主视觉图：地下暗层管道迷宫与满载状态的 Kettenkrad](../assets/refs/off_bg_1.jpg)

* **环境建模看点**：背后多层级混凝土楼梯、高处交叉横跨的粗大黑铁输水管道、右侧垂落的松散电缆与钢结构桁架。
* **载具改装看点**：注意车身左侧外挂的**加宽长方形金属储物边箱**（内装灰色圆筒罐与水杯）、后车斗内的深灰色金属补给箱与软包，以及车尾底部横绑的圆筒副油箱。

---

### 2. 地下暗层走廊透视与管道破损细节（官方背景美术设定稿）
*重点参考下图中**右上角**（地下暗层法兰管道长廊与聚光照明范围）及**左中**（铸铁法兰盘螺栓与管壁厚度）：*

![官方背景美术设定集锦：右上为第1话地下管道长廊与地面裂纹设定](../assets/refs/off_bg_2.jpg)

---

### 3. TV 动画第 1 话《星空》暗层实拍剧照与原作漫画排线对比


![动画第1话剧照1：千户在地下暗层握把驾驶特写，展示车把转向连杆、防寒手套与背后法兰立管比例](../assets/refs/off_ep1_1.jpg)

![动画第1话剧照2：暗层内双人正面同框，展示钢盔高光反射、背景密集黑铁管网暗部层次与尤莉水壶细节](../assets/refs/off_ep1_2.jpg)

![动画第1话剧照3：暗层驻车入睡俯视图，清晰展示车厢内部散热百叶窗、后部灰色金属箱锁扣与地面接缝](../assets/refs/off_ep1_3.jpg)

![原作漫画第1话《01 星空》官方分镜采样：纯黑暗部背景下的手绘平行排线（Hatching）与网点质感参考](../assets/refs/off_manga_ep1.jpg)

* **原作漫画第 1 话《01 星空》完整分镜官方免费阅览页**（新潮社 Kurage Bunch）：[https://kuragebunch.com/episode/10834108156628843815](https://kuragebunch.com/episode/10834108156628843815)（适合提取つくみず手绘抖动描边与交叉排线 Shader 纹理参考）。

---

## 二、 官方角色与武器正交设定参考（可直接垫图建模）

官方公布的角色设定稿包含完整的**全身比例立绘 + 头部正/侧面正交视图 + 多表情五官比例**，以及第 1 话三八式步枪近景机械倒角特写：


![千户（Chito）官方角色设定稿：含全身防寒服褶皱、Brodie碟形钢盔比例及正侧面五官三视图](../assets/refs/off_char_chito.png)

![尤莉（Yuuri）官方角色设定稿：含毛领大衣轮廓、斜挎步枪比例及正侧面头部三视图](../assets/refs/off_char_yuuri.png)

![动画第1话三八式步枪特写：清晰展示枪口箍、准星护翼倒角与金属冷光质感](../assets/refs/off_ep1_4.jpg)

---

## 三、 民间 3D 二创参考（三种美术风格微调方向直观对比）

既然你计划先用该场景测试并微调美术风格，下面精选了海外 3D 社区创作者围绕《少女终末旅行》制作的 **3 种典型渲染风格（写实 PBR 旧化 vs 二渲三卡通描边 vs 复古 Low-Poly）**。每张图下方均附有 **Sketchfab 在线 3D 检视器链接**，建模师点开即可在浏览器内 360 度旋转查看**布线拓扑（Wireframe）、法线贴图与材质通道**：

### 1. 核心载具 Kettenkrad（`-+.-066` 改装版）三种 3D 美术风格对照


![风格方向 A（写实 PBR 重度旧化风）：Enrique Russi 制作的《少女终末旅行》改装版 Kettenkrad，展示细腻掉漆、划痕与泥渍法线](../assets/refs/fan3d_russi_kettenkrad.jpg)

![风格方向 B（二渲三 Toon Outline 描边风）：LuShen 制作的《少女终末旅行》改装版 Kettenkrad，完整还原侧边箱、后行李架与车尾步枪直立挂架](../assets/refs/fan3d_glt_kettenkrad.jpg)

![风格方向 C（复古 Low-Poly / 像素贴图风）：imgvertex 制作的双人+载具极简多边形组合，适合测试一体机超轻量复古独立美学](../assets/refs/fan3d_duo_ride.jpg)

* **在线 3D 拓扑与材质检视链接（支持切换线框模式）**：
  * **方向 A（写实 PBR 改装版）** — *Kettenkrad* by Enrique Russi：[https://sketchfab.com/3d-models/a7a795d80240452d8d1c987e8f44e0cd](https://sketchfab.com/3d-models/a7a795d80240452d8d1c987e8f44e0cd)
  * **方向 B（二渲三描边满载版）** — *Girls' Last Tour's SdKfz2* by LuShen：[https://sketchfab.com/3d-models/9c71f97d4f3f40538b9c5fdfbe705a56](https://sketchfab.com/3d-models/9c71f97d4f3f40538b9c5fdfbe705a56)
  * **方向 C（复古 Low-Poly 组合版）** — *Yuuri and Chito from Girls Last Tour* by imgvertex：[https://sketchfab.com/3d-models/704455c4bece438bad3ee2beaf04bc60](https://sketchfab.com/3d-models/704455c4bece438bad3ee2beaf04bc60)
  * **补充高精度原厂机械结构参考** — *Sd.Kfz. 2 Kettenkrad* by Jonas Detsch：[https://sketchfab.com/3d-models/47d4880e79084182a396059085411728](https://sketchfab.com/3d-models/47d4880e79084182a396059085411728)

---

### 2. 民间 3D 角色建模参考（二渲三面部弧度与 T-Pose 体型比例）


![民间3D角色参考1：DimitriyArts 制作的千户二渲三高精度模型，很好地解决了“平面团子脸在3D侧视角下不崩坏”的脸颊弧度问题](../assets/refs/fan3d_chito_dimitriy.jpg)

![民间3D角色参考2：isogram 制作的千户与尤莉标准 T-Pose 模型，便于核对两人身高差与头盔大小比例](../assets/refs/fan3d_isogram_duo.jpg)

* **在线 3D 角色布线检视链接**：
  * *Chito | Anime Character* by DimitriyArts：[https://sketchfab.com/3d-models/f0de1ca632f7472d9f2500a090ebd890](https://sketchfab.com/3d-models/f0de1ca632f7472d9f2500a090ebd890)
  * *Chito and Yuuri (T-Pose)* by isogram：[https://sketchfab.com/3d-models/36429aa281fd46d48aa747171983b78d](https://sketchfab.com/3d-models/36429aa281fd46d48aa747171983b78d)

---

## 四、 现实原型实车照片与“作中改装差异点”清单

硬表面建模师在参考二战博物馆馆藏 `NSU Sd.Kfz. 2 Kettenkrad` 实车照片制作前叉弹簧、交错负重轮与底盘时，需注意**原作车辆相比历史原厂实车的 3 处关键改装差异**：


![二战实车正面结构参考（Wikimedia Commons）：注意前叉双螺旋外露减震弹簧、Notek防空遮光大灯罩与前轮挡泥板支架结构](../assets/refs/real_kettenkrad_1.jpg)

![二战实车尾部结构参考（法国索米尔装甲博物馆藏）：展示原厂面朝后的双人黑色皮质软垫、尾部拖车牵引钩与橡胶挡泥皮](../assets/refs/real_kettenkrad_rear.jpg)

| 部位 | 二战历史原厂 `Sd.Kfz. 2` 实车 | 《少女终末旅行》作中改装版（建模准绳） |
| :--- | :--- | :--- |
| **车身两侧** | 光滑倾斜装甲板，无外挂储物槽 | 左右履带上方各铆接加装了**长方形敞口金属储物边箱**，用于塞入圆筒罐与水壶 |
| **后排乘员区** | 面朝车尾方向的黑色人造革双人连体软垫 | 拆除了原厂靠背软垫以腾出纵深，尤莉既可背靠行李朝前坐，也可斜躺入睡；腾出的空间塞入深灰色金属补给箱与帆布包 |
| **车尾外挂** | 裸露的军用炮架牵引钩与尾灯 | 车尾右侧护栏加装了**三八式步枪垂直固定卡扣**，车尾下方横置捆绑有一个大型圆筒副油箱 |
