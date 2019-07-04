## 学习json schema

### 相关网址
* 简单介绍 json schema 语法：https://www.jianshu.com/p/8278eb2458c4?winzoom=1

### What is json schema?

* json schema 好像是本次leasing项目的一个前端最基本的一个知识点之一
* json schema 和 json data 的关系好比是 table metadata 和 table data 的关系

![image](http://www.plantuml.com/plantuml/svg/SoWkIImgAStDuShCAqajIajCJbN8AixFUx6yvKLFSpMN0eItVksppLE1OayxPdBLSYNd91ONAoY1P1HI4aiIbK3gdgzPzdH21m7LnSaPgRaGzKXyF1hIyejoY-7gmJozp7oW8Yuk51CLT4iBT6lia1rbzMp1mfUhUlIVxrhsREvyBYGP1RtI0ZsGOeHFbRYGx8ERXc855vT3QbuAAAW0)

### 发布订阅模式

* Subscriber 等价于 listener 函数
* 每次发布都会将 所有 listener 函数执行 run()
* 订阅就是将 listener 函数放入 listeners 集合中
* 发布就是将 listeners 集合中都所有函数执行

![image](http://www.plantuml.com/plantuml/svg/SoWkIImgAStDuIh9BCb9LNYnRj7B6QtwJ_idFjtH_6p5mgTx-hcISnABYnM2IvEAauioarAB3Akv51IIyrDI5P9oyfEpkMenL1WHL65CK8K93XK1fKavcSKPgKKWUI2h93KljQWuEXR8Au18QMW25NF1rIdebXResY6xtwgeD4z34rb5KMPwHWcA8YDCHIdvvNaeQemnrUIafg6QOm9LmvMMdry2L54Cbtc-jlF9xkrFTlLL8tnPg_EqTpDSucdxtcTJDyJaFLlV_spDGaYSl6pU-sJFh1VBbm6vB_RFVB9hDaGLKFnPv_8N2tiWrZcavgK0OnK0)

### 简单Store

* 外部通过Store构造方法将state传给Store
* 外部通过subscribe方法将listener传给Store的listeners数组
* 外部触发dispatch的时候,会遍历执行listeners中的listener函数

![image](http://www.plantuml.com/plantuml/svg/SoWkIImgAStDuIh9BCb9LGWkoIzAVJPdpOjTgv-kc_UyRyEJNMtHG3KbgVh5fKd5oKMPIQdwAPd51OaboHcnNCavYSN544tLN0eAkc2L84PEPd59NcfUQb4nbwtjq_KxdowPzgnlwTF-nRQsG6djzDIIO91I3Ksh5_kdF9qz3wPH6sOBM6hTefSpMdMUzcu66GSsJQ-Wj3X30yRL1Ec0kGQeuMd_nASxca4QqlAB562gz8fAypGqWUvuDg_bPSE2f-rxdqtT0747sEKQcNcP4ETeSjLoEQJcfG330m00)

### redux学习

* 实现redux网址:https://github.com/brickspert/blog/issues/22

### jsonforms学习

* jsonforms 目前leasing项目选型是跑在 react 上的
* jsonforms 又依赖于 Redux
* jsonforms 的data/schema/uischema 都是 json 格式

![image](http://www.plantuml.com/plantuml/svg/RL8_IyD07DtpAMvCGcZtWD0YE7HGQDU2d9UVzBIvXBjVGIcTT11Q444SB1NguYWEYd-6Vfa6qszXBjShRMscU-_z_hnxbvf2AZ7c8effwlYa2PIXu_kaqJewTFpY456abJEL28tyOt8EboMlM0VY3KMn98LIw_7_QZMLXIoHWwgQ6KIhfucCLTdKAD21HYsaQERK6V94A3F1eWeN75rjArYQ25OBlJ2VtMVZfyNqVJ5vpcucsSim6ptyFbwRvkprAt-RElxwyYP4FGPojmUzbnLBaUYj9HjkLP4zqcyBKdohaQ5XzCUWsormJ14afzrz3GChIX0HI91h1KrBcPf1M-Z3GCUbZLwKDfa4Yj32H5gFIfyh4LSfHTPnQNbRBynkxxBFAuFctyFvpyVkUdsv-aQFPMnVaC_6-NHaWYtoN6Lh32Nn2HUmZD8-s1RhzjSJsixVzSZ0AuVP1wc1Y9P_vXy0)
