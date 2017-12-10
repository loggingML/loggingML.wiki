
## 参考

Python 内置 logging 模块源码： 
- https://github.com/python/cpython/blob/3.6/Lib/logging/
- https://github.com/python/cpython/tree/2.7/Lib/logging/

我们要做的是继承Python logging类，override关键方法的实现，并添加新的API。

## 远程连接设置

```python
logging.set_remote(url='', api_key='')
# url: 远程 JSON API Server地址
# api_key: 用于判定用户归属的字符串
#
# 如果url不被设置， 则
#  1. 尝试读取 ~/.loggingML.rc
#  2. 尝试读取 /usr/local/etc/.loggingML.rc  # 或者类似的系统路径
#  3. 使用package中写死的默认值
# 
#  如果没有 api_key, 则上传的实验没有归属者，通过前端浏览器cache来展示最近浏览的实验
```

## 日志相关操作

```python
logging._log(*args, **kwargs)
# https://github.com/python/cpython/blob/2.7/Lib/logging/__init__.py#L1274
# 这个方法是 logging.{info,debug,log,warn,critical,error} 的底层方法
# 给这个方法添加功能：
#  - 把输入数据 + user_api_key + 为当前实验生成的 key_string => 打包成一个字典 （JSON）
#  - 上传到server （过程需要异步，保证网络速度不会影响main thread运行，更不会因为网络异常而爆掉程序）
```

```python
logging.hyper_params(**kwargs)
# 调用上述 _log, 显示对超参做日志 （在用户熟练使用库后可能会调用，本身 {info,debug,error} 等方法内部会把字典当做 超参）
```

```python
logging.metric(epoch=0, batch=0, **kwargs)
# 调用上述 _log, 显示对训练进程中 loss/accuracy 做日志 （在用户熟练使用库后可能会调用，上传到server的日志会自动在后端被parse，把可能的训练metric尽量解析出来。）
```

```python
logging.upload(arg)
# arg 可以是
# - file object
# - file path
# - module (module.__path__ get file path)
```


## 实验创建操作

```python
logging.get_new_experiment(async=True)
# create a mongodb instance for a experiment，用户不需要显示调用
# 如果 async=True, generate an id in client-side and return asynchronously
# 否则，backend server 创建 object, 把 object-id 返回
```

