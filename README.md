# 冰壶对决 · Curling Duel（make.fun 参赛版）

第一人称 3D 冰壶：你（红壶）对 AI（蓝壶），3 局、每局各 4 壶，按真实冰壶规则计分。
按 make.fun 官方 kit 结构组装：`main.ts` 交卷，`game/` 是可直接静态托管的游戏本体。

## 结构

```
├── main.ts                 交卷程序（Node 22 标准库）：拷贝 game/ 与 screenshots/ 到输出目录并用 vendor 库生成 dossier.json
├── serve.ts                本地试玩服务器：node serve.ts -> http://localhost:8080
├── vendor/makefun-game.ts  官方 kit 原件，未改动
├── LICENSE                 MIT（OSI）
├── game/
│   ├── index.html          游戏本体（全部逻辑，含 ?test=1 自检、?top=1/?demo= 演示位）
│   └── vendor/             three.js r187 的 *.min.js 压缩构建（本地 Terser 压缩官方源码）
└── screenshots/            4 张真实运行截图（1 为封面：俯视全道）
```

## 本地验证

```
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts   # 生成 out/dossier.json，两次运行字节一致
node serve.ts                                          # 浏览器打开试玩
```

玩法与数值说明见 game/index.html 内注释；断网可玩，无任何外部请求。
