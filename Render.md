# 命名空间 RandomBuff.Render.CardRender
处理卡牌的渲染，主要基于 unity 相关的组件。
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

# 命名空间 RandomBuff.Render.UI.Component
包含各种 UI 组件
## 类型
**BuffCardTimer**：具有动画效果的数字显示，目前用于游戏内UI绘制计时器。  
**BuffCountDisplay**：具有动画效果的数字显示，目前用于绘制经验条。  
**TMProFLabel**：基于 TMPro 实现的 FLabel，与 FLabel 用法相似。
**BuffLevelBar**：经验条基类。
* **BuffLevelBarDynamic**：继承自 BuffLevelBar ，动态经验条，具有动画效果。  
* **BuffLevelBarStatic**：继承自 BuffLevelBar ，静态经验条，不具有动画效果。  
# 命名空间 RandomBuff.Render.UI.Notification
用于在 Menu 界面中以弹窗形式展示信息
## 类型
**NotificationBanner**：信息弹窗的基类
* **RewardBanner**：继承自 NotificationBanner，获取奖励的弹窗  

**NotificationBannerButton**：信息弹窗中的特殊按钮。  
**NotificationManager**：信息弹窗管理器，属于 Menu.Page。  
# 命名空间 RandomBuff.Render.UI
包含了卡牌渲染在 rw 下的进一步封装实现。  
##  类型
**BuffCard**：UI层初步封装卡牌渲染器，可直接以 rw 常见的方式使用。  
**BuffCardAnimator**：卡牌的动画状态，用于控制卡牌的动画，有多种继承类。  
**BuffCardSlot**：管理 BuffCard 的类，用于自动运行 BuffCard 并处理交互，有多种继承类。  
**CardInteractionManager**：处理 BuffCard 的交互，在 BuffCardSlot 中运行，有多种继承类。
**HelpInfoProvider**：显示帮助信息的类，在 BuffCardSlot 中运行。