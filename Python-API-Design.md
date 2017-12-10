```python

logger.set_remote(url='', api_key='')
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