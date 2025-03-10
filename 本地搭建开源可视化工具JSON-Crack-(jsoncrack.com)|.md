### Features | 特点

💯 Free & open-source. <br/>
🌓 Dark mode.<br/>
🖼️ Export to PNG, SVG, JPEG & clipboard.<br/>
🔍 Zoom and panning support with touch gestures.<br/>
🛠 Wide range of tools - search, json path, node contents, expand/toggle, auto format...<br/>
🔗 Share/Import/Fetch<br/>
🧱 Embeddable iframe widgets.<br/>


### Running Locally

> node 18>

```bash
# 安装依赖
yarn install

# 运行程序
npm dev

```

安装依赖成功
```text
$ yarn install
yarn install v1.22.22
[1/4] Resolving packages...
[2/4] Fetching packages...
[3/4] Linking dependencies...
warning " > @monaco-editor/react@4.6.0" has unmet peer dependency "monaco-editor@>= 0.25.0 < 1".
warning "@monaco-editor/react > @monaco-editor/loader@1.4.0" has unmet peer dependency "monaco-editor@>= 0.21.0 < 1".
warning "react-hot-toast > goober@2.1.13" has unmet peer dependency "csstype@^3.0.10".
[4/4] Building fresh packages...
Done in 108.07s.
```



### Docker

```bash
# Builder
FROM node:18-alpine as builder
WORKDIR /src

# Cache dependencies first
COPY package.json yarn.lock ./
RUN yarn install --frozen-lockfile

# Copy other files and build
COPY . /src/
RUN yarn build

# App
FROM nginxinc/nginx-unprivileged
COPY --chown=nginx:nginx --from=builder /src/out /app
COPY default.conf /etc/nginx/conf.d/default.conf
```
