# B站视频信息MCP服务 bilibili-video-info-mcp

一个用于从Bilibili视频URL中检索字幕、弹幕和评论信息的MCP服务器。
null## 工具列表 Tool List

本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。 本MCP服务封装下列工具，可让模型通过标准化接口调用以下功能。

| 工具 Tool   | 描述 Description         |
|-------|--------------------|
| get_subtitles | 获取B站视频的字幕内容  Args:     url: B站视频链接，例如 https://www.bilibili.com/video/BV1x341177NN      Returns:     列表形式的字幕内容，按语言分组  |
| get_danmaku | 获取B站视频的弹幕内容  Args:     url: B站视频链接，例如 https://www.bilibili.com/video/BV1x341177NN      Returns:     列表形式的弹幕内容  |
| get_comments | 获取B站视频的热门评论  Args:     url: B站视频链接，例如 https://www.bilibili.com/video/BV1x341177NN      Returns:     列表形式的热门评论  |


## 检查服务 ## Inspector

工具在线测试： [https://mcp.xiaobenyang.com/inspector/1777419074164739](https://mcp.xiaobenyang.com/inspector/1777419074164739)

Online Tool test [https://mcp.xiaobenyang.com/inspector/1777419074164739](https://mcp.xiaobenyang.com/inspector/1777419074164739)

## 服务配置 MCP Server Config


> #### 如何获取 XBY-APIKEY ？ How to get XBY-APIKEY ?
> 访问小笨羊科技网站 [https://xiaobenyang.com](https://xiaobenyang.com)，注册用户即可获得APIKEY
> Visit XiaoBenYang website [https://xiaobenyang.com](https://xiaobenyang.com), register and get the APIKEY.

### SSE
```json
{
  "mcpServers": {
    "B站视频信息MCP服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "sse",
      "url": "https://mcp.xiaobenyang.com/1777419074164739/sse"
    }
  }
}
```
### STREAMABLE HTTP
```json
{
  "mcpServers": {
    "B站视频信息MCP服务": {
      "headers": {
        "XBY-APIKEY": "<YOUR_XBY_APIKEY>"
      },
      "type": "streamable_http",
      "url": "https://mcp.xiaobenyang.com/1777419074164739/mcp"
    }
  }
}
```
### STDIO
```json
{
    "mcpServers": {
        "B站视频信息MCP服务": {
          "command": "npx",
          "args": [
            "-y",
            "xiaobenyang-mcp"
          ],
          "env": {
            "XBY_APIKEY": "<YOUR_XBY_APIKEY>",
            "mcpId": "1777419074164739",
          },
          "transport": "stdio"
        }
      }
}

```
