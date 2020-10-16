
Requests模块可以使你方便地发起http请求，requests模块内部使用了urllib3模块。Requests 支持 Python 2.6—2.7以及3.3—3.7，而且能在 PyPy 下完美运行。

官方文档：https://requests.readthedocs.io/zh_CN/latest/

## 两个例子
> Get请求
```python
# 导入 requests模块
import requests
# 使用get方法发起get请求，params是get方法的参数
r = requests.get('https://api.github.com/events',params={'a':1,'b':2,'c': None})
# 获取请求的URL，注意：值为None不会被放到参数内
print(r.url)   # https://api.github.com/events?a=1&b=2
# 获取http返回码 200、403等
print(r.status_code)
# 响应头
print(r.headers)
# 请求头
print(r.request.headers)
# cookies
print(r.cookies)
# 返回结果的文本
text = r.text
# 如果返回的结果是json格式，可以解释成对象，如果无法解释，会抛异常 JSONDecodeError
obj = r.json()
```

> Post请求
```python
# 导入 requests模块
import requests
# 使用post方法发起post请求，data参数是post上传的值
r = requests.post('http://httpbin.org/post', data = {'key':'value'})
# 获取http返回码 200、403等
print(r.status_code)
# 返回结果的文本
text = r.text
# 如果返回的结果是json格式，可以解释成对象，如果无法解释，会抛异常 JSONDecodeError
obj = r.json()
```

> other expamle
```python
 r = requests.put('http://httpbin.org/put', data = {'key':'value'})
 r = requests.delete('http://httpbin.org/delete')
 r = requests.head('http://httpbin.org/get')
 r = requests.options('http://httpbin.org/get')
```

## 编码

Requests 会自动解码来自服务器的内容。大多数 unicode 字符集都能被无缝地解码。

请求发出后，Requests 会基于 HTTP 头部对响应的编码作出有根据的推测。当你访问 r.text 之时，Requests 会使用其推测的文本编码。你可以找出 Requests 使用了什么编码，并且能够使用r.encoding 属性来改变它：
```python
>>> r.encoding
'utf-8'
>>> r.encoding = 'ISO-8859-1'
```

## 会话
会话对象让你能够跨请求保持某些参数。它也会在同一个 Session 实例发出的所有请求之间保持 cookie， 期间使用 urllib3 的 connection pooling 功能。所以如果你向同一主机发送多个请求，底层的 TCP 连接将会被重用，从而带来显著的性能提升。

> Session
```python
# 内网有拦截，这个案例无法在公司内网运行
 
import requests
# 创建会话对象
s = requests.Session()
# 发起第一个请求设置cookies
s.get('http://httpbin.org/cookies/set/sessioncookie/123456789')
# 发起第二个请求获取之前设置的cookies
r = s.get("http://httpbin.org/cookies")
print(r.text)
```

## 一个简单的爬虫例子
```python
# 爬取知乎热榜
 
import requests
# 一个解释html的模块 http://www.jsphp.net/python/show-24-214-1.html  pip install beautifulsoup4
from bs4 import BeautifulSoup
 
headers = {
    'user-agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/75.0.3770.142 Safari/537.36'
}
# 发起请求
r = requests.get('https://www.zhihu.com/billboard',headers=headers)
 
# 解析html
bs = BeautifulSoup(r.text,"html.parser")
 
for item in bs.find_all(attrs={"class":"HotList-itemBody"}):
    title = item.div.string
    redu = item.find(attrs={"class": "HotList-itemMetrics"}).string
     
    print(title,redu)
```