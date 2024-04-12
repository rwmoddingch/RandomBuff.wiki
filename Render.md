# 命名空间 RandomBuff.Render.CardRender
处理卡牌的渲染，主要基于unity相关的组件。
## 类型
**BuffCardRenderer**：卡牌渲染器，管理单个卡牌的各种渲染相关的资源和组件。  
**CardCameraController**：卡牌渲染器组件，管理单个卡牌的渲染相机。  
**CardTextController**：卡牌渲染器组件，渲染卡牌标题和介绍文本。  
**CardHighlightController**：卡牌渲染器组件，控制卡面高光shader的参数。  
**CardGraphTextController**：卡牌渲染器组件，卡牌中渲染装饰字的基类。
* **CardKeyBinderTextController**：继承自 CardGraphTextController ，渲染按键绑定装饰字。
* **CardNumberTextController**：继承自 CardGraphTextController ，渲染剩余轮回数和堆叠层数装饰字。  
  
**CardRendererManager**：池化管理卡牌渲染器和相关物体。  
**CardBasicAssets**：加载处理卡牌渲染相关资源。
# 命名空间 RandomBuff.Render.UI.BuffCondition
专用于游戏内hud绘制condition相关的ui。
## 类型
**BuffConditionHUD**：专用于游戏内hud绘制condition相关的ui。