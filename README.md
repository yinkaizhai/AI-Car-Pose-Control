# AI Car Pose Control 🚗

基于TensorFlow.js和Teachable Machine的AI汽车姿态控制系统，通过摄像头识别用户手势来控制虚拟汽车的移动。

## ✨ 功能特性

- 🎯 **实时姿态识别**：使用TensorFlow.js进行实时人体姿态检测
- 🚗 **虚拟汽车控制**：支持前进、后退、转向等操作
- 🎮 **手势控制**：通过手势控制汽车移动方向
- ⚙️ **档位切换**：支持前进档(D)和倒档(R)切换
- 📱 **响应式设计**：适配不同屏幕尺寸
- 🎨 **实时可视化**：显示姿态关键点和骨骼

## 🚀 使用方法

### 在线体验
直接打开 `car.html` 文件即可体验

### 本地运行
1. 克隆项目到本地
2. 使用本地服务器打开 `car.html`（避免CORS问题）
3. 点击"Start"按钮开始识别
4. 使用手势控制汽车

### 控制说明
- **前进手势**：汽车向前移动
- **停止手势**：汽车减速停止
- **左转手势**：汽车向左转向
- **右转手势**：汽车向右转向
- **空格键**：切换前进档/倒档

## 🛠️ 技术栈

- **前端框架**：原生HTML5 + JavaScript
- **图形库**：p5.js
- **AI模型**：TensorFlow.js + Teachable Machine Pose
- **姿态识别**：PoseNet
- **样式**：CSS3

## 📁 项目结构

```
AI-Car-Pose-Control/
├── car.html              # 主程序文件
├── cartopview.svg        # 汽车俯视图图标
├── README.md             # 项目说明文档
├── LICENSE               # 开源许可证
└── .gitignore           # Git忽略文件
```

## 🔧 自定义训练

项目使用Google Teachable Machine进行姿态模型训练：

1. 访问 [Teachable Machine](https://teachablemachine.withgoogle.com/)
2. 选择"Pose Project"
3. 训练你的自定义姿态
4. 替换代码中的模型URL

## 📄 开源协议

本项目采用 MIT 开源协议，详见 [LICENSE](LICENSE) 文件。

## 🤝 贡献

欢迎提交Issue和Pull Request！

## 📞 联系方式

如有问题或建议，请通过GitHub Issues联系。

---

⭐ 如果这个项目对你有帮助，请给个Star支持一下！
