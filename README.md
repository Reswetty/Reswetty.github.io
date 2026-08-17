# 我的个人网站 — 从 0 到 1 完整教程

这个文件夹里已经放好了一个可以运行的简单个人网站：

```
个人网站搭建/
├── index.html      ← 网站的主页面（内容都写在这里）
├── css/
│   └── style.css   ← 样式文件（控制颜色、字体、排版）
├── js/
│   └── main.js     ← 交互脚本（目前只用来显示年份）
└── README.md       ← 这份教程
```

---

## 第 1 步：搞懂网站是怎么跑起来的

网站其实就是一个"文件夹 + 一台永远开着的电脑（服务器）"：

1. 你写一些文件（HTML 负责内容、CSS 负责外观、JS 负责交互）
2. 把这些文件放到一台"永远开机的电脑"上，这台电脑叫**服务器**
3. 服务器给每个网站分配一个**网址（域名）**，别人输入网址就能看到你的网站

所以搭建网站 = **写文件 + 找地方放（托管）+ 取个好记的名字（域名）**。

---

## 第 2 步：在自己电脑上预览（免费，不用联网）

1. 打开 PowerShell（开始菜单搜索 "PowerShell"）
2. 输入下面的命令并回车，进入本文件夹：

   ```powershell
   cd C:\Users\ccy19\Documents\个人网站搭建
   ```

3. 输入下面的命令并回车，启动一个本地预览服务：

   ```powershell
   python -m http.server 8000
   ```

4. 打开浏览器，访问 http://localhost:8000 就能看到网站了
5. 想停止预览：回到 PowerShell 窗口按 `Ctrl + C`

> 以后每次修改文件，刷新浏览器就能看到新效果。

---

## 第 3 步：把网站改成你自己的

打开 `index.html`，把里面的 `[你的名字]`、自我介绍、作品、邮箱改成你自己的内容。
`style.css` 里改颜色（例如把 `#2563eb` 换成你喜欢的颜色）。

---

## 第 4 步：免费发布到互联网（GitHub Pages）

GitHub 是一个存放代码的网站，它提供免费托管服务，可以让你做的网站 24 小时在线。

### 4.1 注册 GitHub
1. 打开 https://github.com 点 **Sign up** 注册（免费）
2. 记住你的用户名，后面要用

### 4.2 新建一个仓库（仓库 = 存放网站的文件夹）
1. 登录后，点右上角 **+** → **New repository**
2. Repository name 填：`你的用户名.github.io`（必须完全一致，比如 `zhangsan.github.io`）
3. 选 **Public**（公开），然后点 **Create repository**

### 4.3 把网站文件上传到 GitHub
在 PowerShell 里依次输入：

```powershell
cd C:\Users\ccy19\Documents\个人网站搭建
git init
git add .
git commit -m "我的第一个网站"
git branch -M main
git remote add origin https://github.com/你的用户名/你的用户名.github.io.git
git push -u origin main
```

（第一次 push 会要求你登录 GitHub，按提示操作即可）

### 4.4 打开你的网站
1. 回到 GitHub 仓库页面，点 **Settings** → 左侧 **Pages**
2. Source 选 **Deploy from a branch**，Branch 选 **main**，点 **Save**
3. 等 1~2 分钟，访问 `https://你的用户名.github.io` 就能看到你的网站了！

---

## 第 5 步：买域名（让网址更好记）

`用户名.github.io` 太长不好记，我们可以买一个好记的域名，比如 `www.myname.com`。

### 5.1 在哪里买
- 国内：阿里云（aliyun.com）、腾讯云（cloud.tencent.com）—— 支持支付宝，适合国内用户
- 国外：Namecheap（namecheap.com）、GoDaddy —— 支持支付宝/信用卡

> 首次购买一般 30~80 元/年（`.com` 大约 60~80 元/年，`.top`/`.xyz` 等便宜域名 10~30 元/年）。
> 注意：域名按年续费，越晚续约价格越贵，建议开启自动续费。

### 5.2 购买步骤（以阿里云为例）
1. 打开 aliyun.com，注册/登录账号，完成实名认证
2. 搜索框输入你想要的域名（比如 `myname`），点查询
3. 在结果里选一个还没被占用的（显示"可注册"），加入清单 → 去结算
4. 填写域名持有者信息（用真实信息，要实名认证）
5. 支付完成后，在"域名控制台"里就能看到你的域名了

### 5.3 把域名和 GitHub Pages 连接起来（DNS 解析）
1. 在域名服务商那里找到 **DNS 解析 / 解析设置**（阿里云：域名控制台 → 点击域名 → 解析）
2. 添加下面两条记录：

| 记录类型 | 主机记录 | 记录值 | 说明 |
| --- | --- | --- | --- |
| A | @ | 185.199.108.153 | 让 `你的域名` 指向 GitHub |
| A | @ | 185.199.109.153 | 备用 IP |
| A | @ | 185.199.110.153 | 备用 IP |
| A | @ | 185.199.111.153 | 备用 IP |
| CNAME | www | 你的用户名.github.io | 让 `www.你的域名` 也指向 GitHub |

3. 回到 GitHub 仓库：**Settings → Pages → Custom domain** 填你的域名（如 `myname.com`），点 **Save**
4. 在 Custom domain 下面勾选 **Enforce HTTPS**（自动开启免费 HTTPS 证书）
5. 等几分钟到几小时（DNS 生效需要时间），访问 `https://myname.com` 就能看到你的网站了！

> 如果不想用 GitHub Pages，也可以把文件托管到 Vercel（vercel.com）或 Netlify（netlify.com），步骤类似。

---

## 第 6 步：以后怎么更新网站

1. 修改 `index.html` 等文件
2. 在 PowerShell 里输入：

   ```powershell
   cd C:\Users\ccy19\Documents\个人网站搭建
   git add .
   git commit -m "更新内容"
   git push
   ```

3. 等 1 分钟，网站就更新了

---

## 常见问题

**Q：国内访问 GitHub Pages 慢怎么办？**
A：可以改用 Vercel / Netlify，或者把网站放到国内服务器（阿里云/腾讯云），但放国内服务器需要做 ICP 备案（免费，但要 1~2 周）。

**Q：一定要买域名吗？**
A：不一定。`你的用户名.github.io` 本身就是免费可用的网址，买域名只是为了更好记、更专业。

**Q：网站会被别人改吗？**
A：不会。只有你有 GitHub 账号的修改权限。

**Q：出错了怎么办？**
A：把报错信息复制下来，去搜索引擎搜，或者问我。
