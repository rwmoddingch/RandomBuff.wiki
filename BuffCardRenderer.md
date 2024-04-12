# Class BuffCardRenderer
卡牌渲染器，用于管理渲染相关的组件并处理卡牌在场景中的GameObject。
## 继承关系
MonoBehaviour -> BuffCardRenderer
## 字段
```csharp
//该渲染器当前渲染卡牌的静态信息
internal BuffStaticData _buffStaticData
```
```csharp
//该渲染器的唯一id
internal int _id
```
```csharp
//正面贴图
internal Texture _cardTextureFront
```
```csharp
//背面贴图
internal Texture _cardTextureBack
```