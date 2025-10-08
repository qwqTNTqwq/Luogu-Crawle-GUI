
# Luogu-Crawler-GUI

一个基于Python和PyQt5的洛谷题目爬虫工具，带有图形用户界面，支持题目筛选、数据导出和链接批量复制功能。

## ✨ 项目特色

- 🖥️ **美观的GUI界面** - 使用PyQt5构建的用户友好界面
- 🎯 **智能筛选** - 按难度、题解通道状态筛选题目
- 📊 **数据导出** - 支持导出为CSV格式
- 📋 **批量操作** - 一键复制多个题目链接
- 🔄 **实时进度** - 爬取进度可视化显示
- 🚀 **独立运行** - 可打包为EXE文件，无需Python环境

## 📸 界面预览

<img width="1191" height="834" alt="图片" src="https://github.com/user-attachments/assets/d0b50502-e753-4a37-9d0e-80752477ad2a" />


## 🛠️ 技术栈

- **GUI框架**: PyQt5
- **爬虫引擎**: CloudScraper + BeautifulSoup4
- **数据解析**: Regex + lxml
- **反爬应对**: Faker (User-Agent轮换)
- **打包工具**: PyInstaller

## 📥 安装与运行

### 方式一：源码运行

1. **克隆项目**
   ```bash
   git clone https://github.com/your-username/Luogu-Crawler-GUI.git
   cd Luogu-Crawler-GUI
   ```

2. **安装依赖**
   ```bash
   pip install -r requirements.txt
   ```

3. **运行程序**
   ```bash
   python main.py
   ```

### 方式二：直接使用EXE版本

1. 从 [Releases](https://github.com/qwqTNTqwq/Luogu-Crawler-GUI/releases) 页面下载最新版的 `洛谷爬虫.exe`
2. 双击即可运行，无需安装Python环境

## 📋 使用方法

1. **启动程序** - 运行main.py或EXE文件
2. **设置筛选条件**：
   - 选择题目难度（入门、普及-、提高+/省选-等）
   - 选择题解通道状态（开启、关闭、全部）
3. **开始爬取** - 点击"开始爬取"按钮
4. **查看结果** - 在结果表格中浏览爬取的题目信息
5. **导出数据** - 使用"导出CSV"保存数据
6. **复制链接** - 使用右键菜单或批量复制功能

## 🗂️ 项目结构

```
Luogu-Crawler-GUI/
├── main.py                 # 主程序入口
├── requirements.txt        # 项目依赖
├── build.bat              # 打包脚本
├── app.ico                # 应用图标
├── dist/                  # 打包输出目录
├── docs/                  # 项目文档
│   └── screenshots/       # 界面截图
└── README.md              # 项目说明
```

## 🔧 高级功能

### 自定义打包

如需自行打包为EXE文件：

```bash
# 安装PyInstaller
pip install pyinstaller

# 执行打包脚本
./build.bat

# 或直接使用命令
pyinstaller --noconsole --onefile --name="洛谷爬虫" --icon=app.ico main.py
```

## 📊 数据字段

爬取的题目信息包含以下字段：
- 题目ID (Problem ID)
- 题目名称 (Title)
- 难度等级 (Difficulty)
- 题解数目 (Solution Count)
- 题解通道状态 (Solution Access)
- 题目链接 (Link)


## ⚠️ 免责声明

本项目仅用于学习和研究目的：
- 请遵守洛谷的Robots协议
- 控制爬取频率，避免对洛谷服务器造成压力
- 不得将爬取数据用于商业用途
- 项目作者不对使用者行为承担责任

## 🆘 常见问题

**Q: 程序无法启动或闪退？**  
A: 请确保已安装所有依赖，或下载完整的EXE版本。

**Q: 爬取速度很慢？**  
A: 程序已内置延时机制以避免请求过快，这是正常现象。

**Q: 如何批量复制题目链接？**  
A: 使用"批量复制链接"按钮，或通过表格右键菜单操作。

---

**如果觉得这个项目有帮助，请给个⭐Star支持一下！**
