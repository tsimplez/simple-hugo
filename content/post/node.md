---
title: nodejs
date: 2026-03-09
slug: nodejs
categories:
    - nodejs
tags:
    - nodejs
---

## 版本号详解(^和~区别)
[详情](https://www.cnblogs.com/chris-oil/p/9049711.html)

## yarn npm
[参考1](https://www.jianshu.com/p/254794d5e741)
[参考2](https://blog.csdn.net/u010881625/article/details/114541359)

## yarn使用
```shell
npm install -g yarn 

# 删除代理
npm config rm proxy 
npm config rm https-proxy

# 指定源
yarn | npm config set registry https://registry.npm.taobao.org
yarn | npm config set disturl https://npm.taobao.org/dist


yarn config set sass-binary-site http://npm.taobao.org/mirrors/node-sass


yarn

```
