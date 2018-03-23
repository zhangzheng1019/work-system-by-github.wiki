Welcome to the work-system-by-github wiki!
## CI application目录
├── application           项目目录  
│   ├── cache             存放数据或模板的缓存文件  
│   ├── config            项目相关的配置  
│   │   ├── config.php    项目相关的配置文件     
│   │   ├── database.php  数据库相关的配置文件  
│   │   ├── autoload.php  设置自动加载类库的配置文件  
│   │   ├── constants.php 常量配置文件  
│   │   ├── routes.php    路由配置文件  
│   │   ├── email.php     邮箱发件人配置文件  
│   │   ├── github.php    github 配置文件  
│   ├── controllers       控制器目录  
│   │   ├── teacher.php   控制器文件，继承CI_Controller  
│   ├── core              项目的核心程序  
│   ├── helpers           项目的辅助函数  
│   ├── hooks             钩子，在不修改系统核心文件的基础上扩展系统功能
│   ├── language          语言包  
│   ├── libraries         通用类库  
│   ├── logs              日志  
│   ├── models            模型目录  
│   │   ├── teacher_model.php 模型文件，继承CI_Model  
│   ├── system            CI 核心文件  
│   ├── third_party       第三方库  
│   │   ├── welcome.php   视图模板文件，默认后缀名为.php  
│   ├── vendor            引入的github登录库  
│   ├── views             视图目录  
│   ├── index.php             入口文件

## Vue public目录
├── build  
│   ├── build.js  
│   ├── check-versions.js  
│   ├── dev-client.js  
│   ├── dev-server.js  
│   ├── utils.js  
│   ├── vue-loader.conf.js  
│   ├── webpack.base.conf.js  
│   ├── webpack.dev.conf.js  
│   └── webpack.prod.conf.js  
├── config  
│   ├── dev.env.js  
│   ├── index.js  
│   ├── wg_proxy.js       提供数据的接口  
│   └── prod.env.js  
├── index.html            主入口  
├── package.json  
├── dist                  编译的js和css（访问的就是这个文件的内容）  
├── src                   页面相关内容  
│   ├── App.vue           主页面  
│   ├── assets            一些资源文件（图片）  
│   ├── components  
│   │   ├── end           后台管理系统页面  
│   │   ├── front         用户页面  
│   │   ├── End.vue       后台主入口  
│   │   └── Front.vue     前台主入口  
│   ├── rules.js          验证规则  
│   ├── utils.js          封装了ajax  
│   └── main.js   
└── static                资源文件（css,js,fonts）  
