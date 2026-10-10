使用[Zero Omega](chrome-extension://dmaldhchmoafliphkijbfhaomcgglmgd/options.html#!/about) 插件 加上 Whistle 软件配合使用

# ==============================================================================
# 华星 T5 Poros - R2R 模块本地联调配置
# ==============================================================================

# 【关键保险】对整个 UAT 域名启用跨域放行（防止基座加载 4300 资源或本地 8030 接口时报 CORS）
# [t5poros-uat.csot.tcl.com](http://t5poros-uat.csot.tcl.com/) resCors://*

# 【前端】微应用子模块 r2r -> 本地前端开发服务 4300
http://t5poros-uat.csot.tcl.com/r2r/ http://localhost:4300/r2r/

# 【后端】微服务 ims-r2r-service -> 本地后端服务 8030
http://t5poros-uat.csot.tcl.com/api/ims-r2r-service/ http://localhost:8030/api/ims-r2r-service/

# 2. 访问线上 API 时，自动带上本地开发者的 Mock Token 和鉴权头
# 自动合并转发与 Header 注入
[t5poros-uat.csot.tcl.com/api/ims-r2r-service/](http://t5poros-uat.csot.tcl.com/api/ims-r2r-service/) reqHeaders://{zhangxiaowu3.json}

zhangxiaowu3.json
{
  "poros-current-user": "eyJhbGciOiJIUzI1NiJ9.eyJ1aWQiOiJ6aGFuZ3hpYW93dTMiLCJlbXBOdW0iOiIzNjU5NTEiLCJuYW1lIjoi5byg5bCP5LyNIiwidGVuYW50SWQiOiJnZWVrIn0.sqprZgaYZ0UJUSjkSe5c0PyuyyNAvK9wAdgfmbxRAoU"
}
