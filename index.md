# 隐私政策 / Privacy Policy

**扩展名称 / Extension:** 选品助手 · 商品图片批量捕获 / Product Picker
**生效日期 / Effective date:** 2026-12-25

## 中文

本隐私政策说明「选品助手 · 商品图片批量捕获」（以下简称“本扩展”）如何处理与用户相关的数据。

### 1. 我们不收集的数据

本扩展没有开发者运营的服务器、账号系统、统计服务或广告 SDK，不会向开发者或任何第三方出售、出租、交易用户的个人数据，也不会收集用户的浏览历史用于分析或广告用途。

### 2. 本扩展处理的数据

本扩展仅在你主动使用相关功能时，在你的浏览器本地处理以下数据：

- **商品页面内容与图片**：在你打开支持的电商平台（如 1688、淘宝、天猫、京东、拼多多、义乌购、中国制造网、阿里巴巴等）商品页面并使用扫描/捕获功能时，读取页面中的商品标题、规格、价格、图片链接等公开信息。
- **网页聊天内容与附件**：在你主动采集当前页面聊天记录或下载聊天附件时，读取当前聊天页面中展示的消息文本、图片或文件信息。
- **设置与选品清单**：你的界面语言、主题、图片数量阈值、AI 接口配置（服务地址、API Key、模型、提示词、邮件模板）以及已保存的商品清单。
- **导出的文件**：你主动触发的 CSV、图片或聊天附件下载，仅保存到你本机选择的下载位置。

上述数据默认仅保存在浏览器本地存储（`chrome.storage.local`）或你本机，不会自动上传到开发者服务器。

### 3. AI 功能与第三方服务

本扩展的 AI 抽取、AI 合并、邮件生成和模型列表功能由你自行配置的 AI 服务提供方处理。当你触发这些功能时，相关商品信息、聊天文本、提示词或模板会由浏览器直接发送到你配置的服务地址（例如 DeepSeek、OpenAI 或你填写的兼容接口）。你的 API Key 仅保存在浏览器本地存储中，并仅用于向你配置的服务发起请求。

这些请求受你选择的 AI 服务提供方的隐私政策与服务条款约束，开发者无法访问你的 API Key、请求内容或返回结果。若你不使用 AI 功能，本扩展不会向任何 AI 服务发送数据。

### 4. 权限用途

- `storage`：在浏览器本地保存设置、提示词、API 配置和选品清单。
- `sidePanel`：在浏览器侧边栏展示选品工作区。
- `downloads`：将你选择的图片、聊天附件或导出的 CSV 保存到本机。
- `tabs`：识别当前活动标签页及其页面地址，以便在支持的电商页面上工作。
- `host_permissions` / `optional_host_permissions`：访问支持的电商平台页面以读取商品与聊天信息；仅在相关功能需要时请求额外站点权限。

本扩展不会使用上述权限进行与功能无关的数据收集。

### 5. 数据保留与删除

你可以在浏览器中清除本扩展的本地数据、在扩展设置中重置解析词/模板，或直接卸载本扩展。卸载后浏览器会删除本扩展的本地存储数据；你本机已导出的文件需要自行删除。

### 6. 儿童隐私

本扩展不面向 13 岁以下儿童，也不会主动收集儿童的个人信息。

### 7. 政策更新

如本扩展的功能或数据处理方式发生变化，我们可能更新本隐私政策，并在本页面公布最新版本及生效日期。

### 8. 联系方式

如对本隐私政策有疑问或数据相关请求，请通过以下方式联系：

- GitHub Issues: https://github.com/DunHouGo/smart-extention-privacy/issues

## English

This Privacy Policy explains how **Product Picker** (the "Extension") handles user-related data.

### 1. Data we do not collect

The Extension has no developer-operated server, account system, analytics service, or advertising SDK. We do not sell, rent, trade, or transfer users' personal data to the developer or any third party, and we do not collect browsing history for analytics or advertising.

### 2. Data processed by the Extension

The Extension processes the following data locally in your browser only when you actively use its features:

- **Product pages and images**: When you open product pages on supported e-commerce platforms (such as 1688, Taobao, Tmall, JD, Pinduoduo, Yiwugo, Made-in-China, Alibaba, etc.) and use scanning/capture features, the Extension reads public information displayed on the page such as product titles, specifications, prices, and image URLs.
- **Web chat content and attachments**: When you actively capture the current page's chat records or download chat attachments, the Extension reads message text, images, or file information displayed in the chat page.
- **Settings and product lists**: Your interface language, theme, image thresholds, AI configuration (endpoint URL, API key, model, prompts, email template), and saved product lists.
- **Exported files**: CSV files, images, or chat attachments you choose to download are saved only to the download location you select on your device.

By default, the above data is stored only in browser local storage (`chrome.storage.local`) or on your device and is not automatically uploaded to a developer server.

### 3. AI features and third-party services

The Extension's AI extraction, AI merging, email generation, and model listing features are processed by the AI service provider you configure yourself. When you use these features, relevant product information, chat text, prompts, or templates are sent directly from your browser to the endpoint you configured (for example DeepSeek, OpenAI, or a compatible API you provide). Your API key is stored only in browser local storage and used only to send requests to your configured service.

Such requests are subject to the privacy policy and terms of the AI service provider you choose. The developer cannot access your API key, request content, or responses. If you do not use AI features, the Extension does not send data to any AI service.

### 4. Permissions

- `storage`: Saves settings, prompts, API configuration, and product lists locally in the browser.
- `sidePanel`: Displays the product-picker workspace in the browser side panel.
- `downloads`: Saves selected images, chat attachments, or exported CSV files to your device.
- `tabs`: Identifies the active tab and its URL so the Extension can work on supported e-commerce pages.
- `host_permissions` / `optional_host_permissions`: Accesses supported e-commerce pages to read product and chat information; additional site access is requested only when needed for relevant features.

The Extension does not use these permissions for unrelated data collection.

### 5. Data retention and deletion

You can clear the Extension's local data in your browser, reset prompts/templates in the Extension settings, or uninstall the Extension. Uninstalling removes the Extension's local storage data from your browser; files already exported to your device must be deleted by you.

### 6. Children's privacy

The Extension is not directed to children under 13 and does not knowingly collect personal information from children.

### 7. Policy changes

We may update this Privacy Policy if the Extension's features or data practices change. The latest version and effective date will be posted on this page.

### 8. Contact

For questions or data-related requests about this Privacy Policy, contact us via:

- GitHub Issues: https://github.com/DunHouGo/smart-extention-privacy/issues
