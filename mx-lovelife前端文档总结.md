1.背景
  网服入口不够明显，变现收入不高；
  一键搜索icon pv：120w，点击3.4w
  将“一键搜索”替换为“爱生活”后，预估点击6w左右，收入5400/天


2.目的
  为网服提供固定入口，提升该位置变现收入；

3.意义
  提升网服变现收入；
  vue和felx布局实战使用；

~~~
访问地址：
开发：http://dev.imoxiu.cn/~zhangyufeng/dev_netservice/public/lovelife/Index.php?do=Lovelife.Main
测试：http://shop.test.imoxiu.cn/lovelife/Index.php?do=Lovelife.Main
正式：http://shop.moxiu.net/lovelife/Index.php?do=Lovelife.Main
~~~

4.前端技术： 

 4.1 vue2.0
  
  1）页面拆分为6个模块，banner\icon\hot\sortImg\cartoon\sort；

  2）index.ejs文件中，用smarty的方式定义一个变量_data接过后台提供的所有数据(json格式)，优点比ajax减少一次请求，
     百度统计公共函数添加到本页面中，因为就一个公用函数，没必要单独引用js文件；

  3) app.vue文件中，export 分别定义好6个模块，用import分别把6个模块引入；
     本项目中公共特有的 class定义在本文件中，方便其它模块引用，也不会导致 base\mixin\var文件 过大；

  4）模块（六个）中，用vue和之前单纯html的区别：
     * : = v-bind 动态地绑定一个或多个特性(:img \ :class \ :style), 以前的 herf="url",vue中 :href="数据.url" 而不是:href={{数据.url}};
     * @ = v-on 绑定事件监听器,以前的 click="可以直接写行内\方法", vue中 @click="方法" 如：@:click="tongJi(data.banner.title)"， 
           不能直接写行内;
     * 引用公共方法时 要在 下面挂载下
                methods:{
			tongJi
		}

 
 4.2 scss 注意点

     * 页面中用scss 要 <style lang="scss">，声明个类型;
     * 每个子模块用到 公共样式(base.scss)时都要单独引用 ，因为父模块引用了 子模块也引用不到;
     * @mixin的样式，父模块引用 子模块也是引用不到的，入在公共base.scss 里子模块里引用下;
     * 公用兼容的一些样式都可以写成 @mixin,方便引用和维护,
       如这次cartoon\sort模块中的6个按钮，写在@mixin里,如：

~~~
        @mixin bg-btn-radius($colorF,$colorT,$borderC) {
          background:-webkit-gradient(linear, 0 0, 0 100%, from($colorF), to($colorT));
          background:gradient(linear, 0 0, 0 100%, from($colorF), to($colorT));
          border-bottom:.1rem solid $borderC;
          border-radius:.1rem;         
          height: .78rem;
          line-height: .68rem;
          text-align: center; 
          display: inline-block;
          color: #fff;
        }

~~~

       模块引用时进行传入不同的色值即可(@include bg-btn-radius(#fe92be,#ff57a6,#eb3e90);)，不用向以前一样，写6次;

     * 公用的的色值，可以定义在公共文件里方便引用和维护，如 $color-f:#fff;引用时直接写color:$color-f;

5.小坑：
   * flex布局时在安卓4.3以下版本不兼容，处理方法，子级元素加入 display: inline-block;
   * border-width:.01rem在安卓4.3以下版本不兼容,处理方法，改为px;

6.前期和后台php同学配合很慢，关键点在于，沟通不到位，有时自己想的别人未必知道，以后还是以文档的方式进行，
  项目的进度会比较快，特别是刚开始配合的同事；

7.现在项目中前端需要什么：
  在服务器上存放文件的地方；
  访问地址，包括：开发、测试、正式
  数据接口，json格式的数据，如：

~~~
    JSON{
        "code": 200,
        "data": {
            "count": 362,
            "ip": [
                {
                    "geoCoord": [
                        116.99,
                        30.02
                    ],
                    "name": "上海"
                },
                {
                    "geoCoord": [
                        102.32,
                        25.09
                    ],
                    "name": "*"
                }
             ]
        }
    }

~~~
  


