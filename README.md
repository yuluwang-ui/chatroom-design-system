# Chatroom AI 组件库

[下载最新版组件包](https://github.com/yuluwang-ui/chatroom-design-system/releases/latest)

下载 Release 附件中的 `Chatroom-Design-System.zip`，解压后从包内 `README.md` 选择 Buyer 或 Seller 的入口。组件规格、素材和查询脚本都在包内。引用原节点的样例需要访问对应的 Figma 文件。

## 本地查询示例

在解压后的目录中运行以下命令，查询 Seller 的 1093 居中卡片。

```sh
node scripts/resolve-card.js '{"type":"card","view":"Seller","msgType":1093}'
```
