# TPshop 自动化测试项目

## 项目简介

这是一个基于 Selenium + pytest 的 Web 自动化测试项目，用于测试 TPshop 电商平台的核心功能。项目采用 Page Object Model（页面对象模式）设计，实现了测试代码与页面元素的分离，提高了代码的可维护性和复用性。

## 项目功能

本项目覆盖了以下测试场景：

- **登录功能测试** (`test_1login.py`)
  - 支持数据驱动测试
  - 验证登录成功/失败场景

- **购物车功能测试** (`test_cart.py`)
  - 商品搜索
  - 添加商品到购物车
  - 验证添加结果

- **订单功能测试** (`test_order.py`)
  - 提交订单
  - 订单支付
  - 验证订单状态

## 项目结构

```
AutoTest_TPshop(181~203)/
├── base/                    # 基础类
│   ├── base_action.py      # 基础操作类（封装Selenium操作）
│   └── base_analyze.py     # 数据解析类
├── config/                  # 配置文件
│   └── logging_config.py   # 日志配置
├── data/                    # 测试数据
│   └── login_data.json     # 登录测试数据
├── log/                     # 日志文件
│   └── tpshop.log          # 测试日志（按天切割）
├── page/                    # 页面对象
│   ├── index_page.py       # 首页
│   ├── login_page.py       # 登录页
│   ├── goods_search_page.py # 商品搜索页
│   ├── goods_detail_page.py # 商品详情页
│   ├── cart_page.py        # 购物车页
│   ├── order_page.py       # 订单页
│   ├── order_pay_page.py   # 订单支付页
│   └── home_page.py        # 个人中心页
├── scripts/                 # 测试脚本
│   ├── test_1login.py      # 登录测试
│   ├── test_cart.py        # 购物车测试
│   └── test_order.py       # 订单测试
├── screenshot/              # 截图目录
├── report/                  # 测试报告
│   └── report.html         # HTML测试报告
├── utils/                   # 工具类
│   └── driver_utils.py     # 浏览器驱动管理
└── pytest.ini              # pytest配置文件
```

## 环境要求

- Python 3.6+
- Chrome 浏览器
- ChromeDriver（需与Chrome版本匹配）

## 依赖安装

### 1. 安装 Python 依赖

```bash
pip install selenium pytest pytest-html
```

### 2. 安装 ChromeDriver

**方法一：使用包管理器安装（推荐）**

macOS:
```bash
brew install chromedriver
```

**方法二：手动安装**

1. 查看 Chrome 版本：打开 Chrome -> 设置 -> 关于 Chrome
2. 下载对应版本的 ChromeDriver：https://chromedriver.chromium.org/
3. 将 ChromeDriver 添加到系统 PATH

**方法三：使用 webdriver-manager（推荐）**

```bash
pip install webdriver-manager
```

然后修改 `utils/driver_utils.py` 中的驱动初始化代码。

## 配置说明

### 1. 测试数据配置

测试数据位于 `data/login_data.json`，格式如下：

```json
{
  "login_success": {
    "username": "17150312012",
    "password": "123456",
    "code": "8888",
    "msg": "我的账户"
  }
}
```

### 2. 测试URL配置

当前测试URL硬编码在测试脚本中为 `http://localhost/`，如需修改，请在对应的测试脚本中更改。

### 3. pytest 配置

`pytest.ini` 配置文件说明：

```ini
[pytest]
addopts = -s --html=report/report.html  # 输出详细日志并生成HTML报告
testpaths = ./scripts                    # 测试脚本路径
python_files = test_*.py                # 测试文件命名规则
python_classes = Test*                   # 测试类命名规则
python_functions = test_*                # 测试方法命名规则
```

## 运行测试

### 运行所有测试

```bash
pytest
```

### 运行指定测试文件

```bash
# 运行登录测试
pytest scripts/test_1login.py

# 运行购物车测试
pytest scripts/test_cart.py

# 运行订单测试
pytest scripts/test_order.py
```

### 运行指定测试类或方法

```bash
# 运行指定测试类
pytest scripts/test_1login.py::TestLogin

# 运行指定测试方法
pytest scripts/test_1login.py::TestLogin::test_login
```

### 查看详细日志

```bash
pytest -s -v
```

## 测试报告

测试运行完成后，会在 `report/` 目录下生成 HTML 格式的测试报告 `report.html`，可在浏览器中打开查看详细的测试结果。

## 日志说明

- 日志文件位置：`log/tpshop.log`
- 日志按天切割，保留最近3天的日志
- 日志同时输出到控制台和文件
- 日志格式包含：时间、级别、模块名、文件名、函数名、行号、消息

## 代码设计说明

### Page Object Model (POM)

项目采用页面对象模式，将页面元素和操作封装在对应的 Page 类中：

- **BaseAction**: 封装了基础的 Selenium 操作（查找元素、点击、输入等）
- **Page 类**: 继承 BaseAction，封装特定页面的元素定位和操作方法

### 数据驱动测试

使用 JSON 文件存储测试数据，通过 `base_analyze.py` 中的 `analyze_data()` 函数解析数据，实现数据驱动测试。

### 浏览器驱动管理

`DriverUtils` 类采用单例模式管理浏览器驱动，确保测试过程中只创建一个浏览器实例，提高测试效率。

## 注意事项

1. **验证码处理**: 当前测试数据中的验证码为固定值 `8888`，实际使用时需要根据测试环境调整
2. **等待时间**: 代码中使用了 `time.sleep()` 进行固定等待，建议改为显式等待（WebDriverWait）以提高测试稳定性
3. **测试环境**: 确保测试环境（TPshop）已正确部署并可访问
4. **浏览器版本**: 确保 ChromeDriver 版本与 Chrome 浏览器版本匹配

## 常见问题

### Q: ChromeDriver 版本不匹配怎么办？

A: 确保 ChromeDriver 版本与 Chrome 浏览器版本匹配。可以使用 `webdriver-manager` 自动管理驱动版本。

### Q: 测试报告没有生成？

A: 检查 `report/` 目录是否存在，如果不存在请手动创建。

### Q: 日志文件没有生成？

A: 检查 `log/` 目录是否存在，如果不存在请手动创建。

## 改进建议

1. 添加 `requirements.txt` 文件管理依赖
2. 将测试URL配置化（使用配置文件或环境变量）
3. 使用显式等待替代固定等待（`time.sleep()`）
4. 添加更多测试用例覆盖边界场景
5. 集成 CI/CD 实现自动化测试
6. 添加测试数据清理机制（测试前后清理数据）

## 作者

AutoTest_TPshop 项目

## 许可证

本项目仅供学习和测试使用。


