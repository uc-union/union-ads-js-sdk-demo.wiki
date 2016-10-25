## 背景

相当长的一段事件里，我们的BD都在为一件事苦恼：CP的应用中看到了admob或者facebook的广告，但是不知道该广告到底是来自CP自己接入了admob还是U盟广告SDK.
为了解决这一痛点，增强Ｕ盟广告的可识别性，我们在所有来自Ｕ盟广告SDK的广告中加入了Ｕ盟角标。

## 角标详述

 - 样式
  U盟角标为![角标](https://github.com/uc-union/union-ads-js-sdk-demo/wiki/res/imgs/admark.png)。

 - 示例
  加上角标之后的Ｕ盟广告以及adsense广告如下图所示:
  ![角标示例](https://github.com/uc-union/union-ads-js-sdk-demo/wiki/res/imgs/admark-sample.png)。

  > **注意**：上图中的adsense广告，角标在最坐标的空白部分，这是由于我们无法确定adsense的广告中图片的位置，只能放在其广告的最左边。

