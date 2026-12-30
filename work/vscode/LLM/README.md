VSCode内置（built-in/无需手动安装）了Copilot插件（chat）

使用自己的OpenAI Compatible的API Provider(Language Model)

参见：https://code.visualstudio.com/docs/agent-customization/model-providers

需要先配置
"chat.agentHost.byokModels.enabled": true
"chat.agentHost.byokModels.directEndpoints.enabled": true


下面的copilot harness 添加模型，然后用图形化界面添加custom endpoint,apikey（图形化界面才安全）然后其他信息可以打开JSON格式手动编辑本地的chatLanguageModels.json（虽然是本地，但是ssh的时候也能让远端使用），格式示例：

```
[
	{
		"name": "MyLLM",
		"vendor": "customendpoint",
		"apiKey": "${input:chat.xjxjcnxjxjdjxxxx}",
		"apiType": "messages",
		"models": [
			{
				"id": "claude-opus-4-7",
				"name": "claude-opus-4-7(myllm)",
				"url": "https://<baseurl>",
				"toolCalling": true,
				"vision": true,
				"maxInputTokens": 200000,
				"maxOutputTokens": 64000,
				"requestHeaders": {
					"key": "value"
				}
			}
		]
	}
]
```
注意
chat的 model列表中 相同的模型id只会显示一条，所以id不要重名
外层的name是组名可以自己起名；内层的name是显示的名称也可以自己起名；
常见报错1：No lowest priority node found：maxInputTokens配置太小；
常见报错2：temperature is deprecated for this model：没有使用正确的代理url；
常见报错3：gateway request exception, please auth first：没有写对requestHeaders；
apiType，默认是"chat-completions"，还有"messages"，取决于模型提供商支持哪种，一般openAI用"chat-completions"(/v1/chat/completions)，而anthropic用"messages"（/v1/messages）
如果显式配置了apiType，那么baseurl就不用写后缀（vscode自动帮拼接好了），否则可能需要写/v1/messages这种到url里；



配置rule/instructions（~/.claude/CLAUDE.md），参考：
https://code.visualstudio.com/docs/agent-customization/custom-instructions?referrer=in-product#_use-a-claudemd-file