## Vue 项目默认页面设置流程
### 1. 应用入口 - main.js
```
const app = createApp(App);
app.use(Antd).use(store).use(router).mount('#app');
```
这里创建 Vue 应用并挂载到 #app 元素上，同时引入了路由。

### 2. 根组件 - App.vue
```
<template>
  <router-view/>
</template>
```
根组件只包含一个 <router-view/> ，用于显示路由匹配到的组件。

### 3. 路由配置 - router/index.js
关键路由配置：

路由 配置 说明 / main.vue 主框架页面（需要登录） /login login.vue 登录页面 '' (空路径) redirect: '/welcome' 默认重定向到欢迎页

### 4. 路由守卫 - router/index.js#L46-L65
```
router.beforeEach((to, from, next) => {
  if (to.matched.some(function (item) {
    return item.meta.loginRequire
  })) {
    const _member = store.state.member;
    if (!_member.token) {
      // 未登录，跳转到登录页
      next('/login');
    } else {
      next();
    }
  } else {
    next();
  }
});
```
## 完整访问流程
```
用户访问网址
    ↓
匹配空路径路由 '' → 重定向到 '/welcome'
    ↓
'/welcome' 属于 '/' 的子路由，需登录验证
    ↓
路由守卫检查 store.state.member.token
    ↓
┌─────────────────┬─────────────────┐
│  未登录         │  已登录         │
│  token 为空     │  token 存在     │
├─────────────────┼─────────────────┤
│  跳转到 /login  │  显示 welcome   │
│  [login.vue]    │  [welcome.vue]  │
└─────────────────┴─────────────────┘
```
## 总结
访问网址时的默认页面由两个关键配置决定：

1. 空路径重定向 ： router/index.js#L37-L39 配置将根路径重定向到 /welcome
2. 路由守卫 ：根据是否登录，决定显示登录页还是欢迎页