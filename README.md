# steamkitgo

SteamKitGo V38.2 公开分发包（直接启动 + 后台注入 + R010 按需下发）。

- installer: `激活助手V38.2.exe` (3.0.8.2)
- runtime: `steams.zip` 3,447,828 bytes, SHA-256 `d9620b168c10c5fc071b57c058c77e3b8d559692a7637eb1da9682b32a6539a2`
- launcher: `skg_v35_launcher.exe` 180,736 bytes, SHA-256 `d935b27b257752801ccda7477fd8fa841464d5c5e84b185d0a766aa636d72dd7`
- The public ZIP contains no `skg_r010_agent.exe`. The R010 agent is fetched after a successful activation through a short-lived signed URL from the API.

Entry:

```powershell
irm steamkitgo.com | iex
irm 8.154.20.167 | iex
```
