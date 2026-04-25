# `usecase-diagram.drawio` 打开与导出指南

你现在已经有文件：`docs/usecase-diagram.drawio`。

## 用例图简述（可直接复制）
本用例图描述了爱购电商系统中用户、商家、管理员三类参与者与系统功能的交互关系。
用户侧覆盖首页浏览、商品浏览、购物车、下单与个人中心等核心流程。
商家侧重点在商品发布/管理与订单处理，管理员侧负责用户、商家、商品分类、日志与充值记录等后台管理。

## 方法一：用浏览器打开（最简单）
1. 打开 https://app.diagrams.net/
2. 首次会问你保存位置，选 **Device（设备）** 即可。
3. 点击 **Open Existing Diagram（打开已有图）**。
4. 选择项目里的 `docs/usecase-diagram.drawio` 文件。
5. 打开后就能看到用例图，直接拖动、改文字都可以。

## 方法二：拖拽打开
1. 先打开 https://app.diagrams.net/
2. 把 `docs/usecase-diagram.drawio` 文件直接拖进网页。
3. 自动加载后即可编辑。

## 黑白样式检查
如果你改动后想继续保持黑白：
- 选中图形后，右侧 **Style** 面板里把：
  - Fill（填充）设为 `none` 或白色
  - Stroke（描边）设为黑色
  - 字体颜色设为黑色

## 导出图片给老师/同学
编辑完成后：
1. 菜单 **File -> Export as**
2. 可选 `PNG` / `JPEG` / `PDF` / `SVG`
3. 一般交作业推荐 `PNG`（最通用）

## 常见问题
### 1) 打不开文件
- 确认文件后缀是 `.drawio`
- 确认不是把 XML 内容复制错到了 `.txt`

### 2) 文字显示乱码
- 直接在 draw.io 里重新输入一次中文即可
- 导出时优先用 `PNG` 或 `PDF`

### 3) 想继续让我帮你改图
你可以直接说：
- “加一个参与者：管理员”
- “把订单管理拆成退款/退货两个用例”
- “按我的论文功能点重画一版”

## 当前这版图的内容说明
- 已按项目模块命名绘制（例如：`shangpinxinxiList`、`ordersList`、`cartList`、`addressList`）。
- 参与者包含：`用户（yonghu）`、`商家（shangjia）`、`管理员`。
- 适合直接放到课程设计/毕业设计文档中。


## 重要：如果出现 PlantUML Syntax Error
出现该报错表示导入方式错误：你使用了 PlantUML 导入入口。

`.drawio` 文件应使用 **Open Existing Diagram** 直接打开，
不要使用 `Arrange -> Insert -> Advanced -> PlantUML`。
