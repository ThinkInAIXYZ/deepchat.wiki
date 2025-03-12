## Deepchat 0.0.8版本后支持了自定义搜索引擎

### 使用方式

1. 首先设置一个合理的搜索助手模型
<img width="800" alt="image" src="https://github.com/user-attachments/assets/b46b5423-33ee-4215-92bd-4861ded1e4fc" />

搜索助手模型建议选一个上下文比较长，但是比较快的模型，不建议使用推理模型，比较推荐的有 llama-70b qwen2.5-72b qwen2.5-35b
这个模型会帮助你解析和分析搜索结果。

2. 然后点击搜索引擎设置项边上的加号
<img width="307" alt="image" src="https://github.com/user-attachments/assets/c639edfd-de14-4589-b12f-d0e23dbde012" />

在如下对话框中输入搜索引擎的名字和搜索网址

<img width="400" alt="image" src="https://github.com/user-attachments/assets/abcf7ab3-5a96-416b-8e7e-a2e28ad5f91a" />

比如以Google为例，Google的一个搜索地址一般是

`https://www.google.com/search?q=今天天气`

那么你在搜索网址中就要填入

`https://www.google.com/search?q={query}`

这里的 {query} 非常重要，是一个占位符，如果缺少这部分整个功能讲无法正常使用，当然你也可以用比较复杂的多参数的搜索网址，比如

duckduckgo 的图片搜索地址如下：

`https://duckduckgo.com/?t=h_&q=月亮图片&iax=images&ia=images`

那么你可以在搜索网址中填入：

`https://duckduckgo.com/?t=h_&q={query}&iax=images&ia=images`

从而实现自定义的duckduckgo搜索。

---

## Deepchat 0.0.8 Version Now Supports Custom Search Engines

### Usage Instructions

1. First, set up a suitable search assistant model.
<img width="1540" alt="image" src="https://github.com/user-attachments/assets/b46b5423-33ee-4215-92bd-4861ded1e4fc" />

It is recommended to choose a model with a long context but fast performance. Avoid using inference models. Some recommended models include llama-70b, qwen2.5-72b, and qwen2.5-35b. This model will help you parse and analyze search results.

2. Then, click the plus sign next to the search engine settings.
<img width="307" alt="image" src="https://github.com/user-attachments/assets/c639edfd-de14-4589-b12f-d0e23dbde012" />

In the dialog that appears, enter the name of the search engine and the search URL.

<img width="589" alt="image" src="https://github.com/user-attachments/assets/abcf7ab3-5a96-416b-8e7e-a2e28ad5f91a" />

For example, let’s take Google. A typical Google search URL looks like this:

`https://www.google.com/search?q=今天天气`

In the search URL field, you should enter:

`https://www.google.com/search?q={query}`

The `{query}` placeholder is crucial. If this part is missing, the feature won’t work properly. You can also use more complex multi-parameter search URLs, such as:

For DuckDuckGo’s image search, the URL is:

`https://duckduckgo.com/?t=h_&q=月亮图片&iax=images&ia=images`

In the search URL field, you can enter:

`https://duckduckgo.com/?t=h_&q={query}&iax=images&ia=images`

This allows you to customize DuckDuckGo searches.

---

The following `<url-content>` tags contain specific information about the links mentioned above:

