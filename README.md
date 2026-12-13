# PS5- 串流教程站

PS5 远程串流（Tailscale + 串流软件）排查教程站，含分步图文、常见问题、联系入口。

## 在线访问
https://xyykx43.github.io/PS5-/

## 结构
| 路径 | 作用 |
| --- | --- |
| `index.html` | 主页面 |
| `config.js` | Supabase 配置；留空时降级为本地哈希模式 |
| `netlify/functions/chat.js`、`chat-proxy-worker.js`、`ps5-chat-scf.js` | 评论代理（Netlify / Worker / SCF 三种部署） |
| `tutor/`、`remote/`、`local/` | 教程配图 |
| `部署说明.md` | 部署步骤 |
| `ps5-chat-scf.js` | 腾讯云函数版评论接口 |

## 说明
评论与好评接 Supabase；`SUPABASE_URL` / `SUPABASE_ANON_KEY` 未填时自动降级，不会报错。
