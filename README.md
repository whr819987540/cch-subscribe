# 网络连接

## 方案1：校园网内直连（简单，推荐）

将后面的`base_url`直接替换为`base_url = "http://172.28.7.174:35666/v1/responses"`



## 方案2：tailscale穿透（比较麻烦，不推荐，不适合大规模部署）

下载tailscale并访问某台机器

[Download | Tailscale](https://tailscale.com/download)

**访问权限需要我手动添加邮箱**

# cc-switch

## 下载

[Releases · farion1231/cc-switch](https://github.com/farion1231/cc-switch/releases)

## 我会向你分享

给我邮箱，我给你分享一个API KEY

## 配置

![image-20260601191804423](https://raw.githubusercontent.com/whr819987540/pic/main/image-20260601191804423.png)

![image-20260601191843600](https://raw.githubusercontent.com/whr819987540/pic/main/image-20260601191843600.png)

```bash
whr-claude-code-hub

https://whr-claude-code-hub.searobin-alpha.ts.net

{API KEY}

https://whr-claude-code-hub.searobin-alpha.ts.net/v1/responses
```

再往下：

auth.json

```json
{
  "OPENAI_API_KEY": "{APY_KEY}"
}
```

config.toml

```json
model_provider = "whrcch"
model = "gpt-5.6-sol"
model_reasoning_effort = "high"

[model_providers.whrcch]
name = "whr-cch"
base_url = "https://whr-claude-code-hub.searobin-alpha.ts.net/v1/responses"
wire_api = "responses"
requires_openai_auth = true
supports_websockets = false
```

# 下载codex-win版本

[Windows – Codex app | OpenAI Developers](https://developers.openai.com/codex/app/windows)

或者

[Releases · openai/codex](https://github.com/openai/codex/releases)

# 最终效果

![image-20260601193611654](https://raw.githubusercontent.com/whr819987540/pic/main/image-20260601193611654.png)

# 常见问题

## tailscale新用户

tailscale注册后，新用户默认需要添加第二个设备

![image-20260620001058465](https://raw.githubusercontent.com/whr819987540/pic/main/image-20260620001058465.png)

滑到页面最下绕过（[Tailscale是否需要至少2个设备？ : r/Tailscale](https://www.reddit.com/r/Tailscale/comments/1qls4ky/does_tailscale_require_a_minimum_of_2_devices/?tl=zh-hans)、[Sharing with friend "Waiting for your second device" : r/Tailscale](https://www.reddit.com/r/Tailscale/comments/1qie9af/sharing_with_friend_waiting_for_your_second_device/)）：

![image-20260620001127733](https://raw.githubusercontent.com/whr819987540/pic/main/image-20260620001127733.png)

然后进入：

![image-20260620001149187](https://raw.githubusercontent.com/whr819987540/pic/main/image-20260620001149187.png)

接受通过邮件发送的tailscale邀请，出现`40902`这个machine即可。

DNS解析验证：`tailscale ping 40902`应该通过。

---

其它: 见群聊的录屏与聊天记录