天气预报网页关键技术说明报告
一、项目介绍

天气预报查询网页，实现城市搜索、实时天气、5 天预报、自动定位、本地缓存，适配手机和电脑，使用 HTML5、CSS3、ES6 JS 开发。

二、HTML5 关键技术
1. 视口适配移动端
html代码

<meta name="viewport" content="width=device-width, initial-scale=1.0">

2. 语义标签搭建页面结构
html

<header>标题区</header>
<main>页面主体</main>
<section>搜索/天气模块</section>

3. 交互输入框与按钮
html

<input id="city-input" placeholder="输入城市">
<button id="search-btn">搜索</button>
<button id="location-btn">定位</button>

三、CSS3 关键技术
1. Flex 弹性布局，自适应排版
css

.search-box {
  display: flex;
  flex-wrap: wrap;
  gap: 10px;
}

2. 媒体查询，手机端改变布局
css

@media(max-width:768px){
  .search-box { flex-direction: column; }
}

3. 卡片样式、渐变背景
css

body { background: linear-gradient(135deg,#74b9ff,#0984e3); }
.weather-card { border-radius:16px; background:rgba(255,255,255,0.9); }

4. 统一盒模型
css

* { margin:0; padding:0; box-sizing:border-box; }

四、JavaScript ES6 关键技术
1. 箭头函数、页面加载读取本地缓存
js

window.onload = () => {
  const city = localStorage.getItem("lastCity");
}

2. 点击、回车搜索事件
js代码

searchBtn.addEventListener("click", searchWeather);
cityInput.addEventListener("keydown",e=>e.key==="Enter"&&searchWeather())

3. localStorage 保存上次搜索城市
js

localStorage.setItem("lastCity", city);

4. 模板字符串动态渲染天气
js

nowBox.innerHTML = `<div>城市：${city} 温度：${temp}℃</div>`

5. map 批量生成多天预报卡片
js

forecastBox.innerHTML = list.map(item=>`<div>${item.fxDate}</div>`).join("")

6. 浏览器定位 API 获取当前城市
js

navigator.geolocation.getCurrentPosition(pos=>{
  // 根据经纬度查询天气
})

7. fetch 请求天气 API
js

const getData = async ()=>{
  const res = await fetch(`接口地址?key=${密钥}`)
}

五、整体总结
HTML：搭建页面结构，适配手机；
CSS：弹性布局 + 媒体查询实现响应式页面，美化卡片样式；
JS：实现搜索、定位、数据渲染，本地存储保存记录，请求天气 API 拿取数据。
