
## 背景

冒险岛js脚本已经存在了很久，有些人可能写起来很顺手，但难免有些人对现有的脚本框架不满意。前段时间，群里有人在讨论无状态脚本的实现。现有的有状态脚本是通过定义一个status，然后根据status判断当前进行到第几轮对话，进而做业务判断。而无状态脚本，则无需这些操作。

现有的js有状态脚本框架，在写一些复杂的脚本时，会让脚本的复杂度提升几倍。复杂的脚本难以理解，嵌套严重，让很多新手望而生畏。经过2天的思考和设计，北斗NextLevel无状态脚本框架诞生了。

## 介绍

北斗NextLevel框架剔除了层级的概念，让脚本更加线性化、直观。与原来的脚本相比，在写一些复杂度高的脚本时，思路会更加清晰，也能让代码更加容易理解。

通过北斗NextLevel框架编写脚本，只需要考虑你的上一步是什么，你的下一步该做什么，无需在乎整个脚本上下文。有关上下文的处理，在框架内部已经帮你自动处理好了，能让你在编写脚本时更加专注当前。

北斗NextLevel框架提供了一个新的脚本开发思路，并没有对整个架构做颠覆性的修改。同时，北斗NextLevel框架的引入，并没有使原来的脚本框架不可用，二者是互不影响的。现有的框架支持有状态和无状态同时使用，自由切换，但不建议这么做。如果是混合使用，可能导致当前状态判断更加混乱，理解起来更加复杂。如果你没有一个清晰的思路，那只是徒增麻烦。

- 原有状态脚本开发思路

![有状态](https://github.com/user-attachments/assets/b290665f-fd12-45c6-9359-20e1c0ddd302)

- NextLevel框架脚本开发思路

![NextLevel无状态](https://github.com/user-attachments/assets/c6cbe0da-5873-4844-967e-e63e1e4b3ef3)

## 用法

### sendNextLevel

接口方法：

```java
/**
 * 只有下一步的对话
 * 对应sendNext
 *
 * @param nextLevel 下一步方法
 * @param text      对话内容
 */   */
public void sendNextLevel(String nextLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_NEXT);
    nextLevelContext.setNextLevel(nextLevel);
    sendNext(text);
}
```

使用示例：

```javascript
function test() {
   // 点击下一步，会自动调用levelDispose方法
   cm.sendNextLevel("Dispose", "这是一个只有下一步的方法");
}


function levelDispose() {
    cm.dispose();
}
```

### sendLastLevel

接口方法：

```java
/**
 * 只有上一步的对话
 * 对应sendPrev
 *
 * @param lastLevel 上一步方法
 * @param text      对话内容
 */
public void sendLastLevel(String lastLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_LAST);
    nextLevelContext.setLastLevel(lastLevel);
    sendPrev(text);
}
```

使用示例：

```javascript
function level1() {
   // 点击上一步，会自动调用level2方法
   cm.sendLastLevel("2", "这是一个只有上一步的方法");
}


function level2() {
    // 点击下一步，会自动调用level1方法
    cm.sendNextLevel("1", "这是一个只有下一步的方法");
}
```

### sendLastNextLevel

接口方法：

```java
/**
 * 有上一步和下一步的对话
 * 对应sendNextPrev
 *
 * @param lastLevel 上一步方法
 * @param nextLevel 下一步方法
 * @param text      对话内容
 */
public void sendLastNextLevel(String lastLevel, String nextLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_LAST_NEXT);
    nextLevelContext.setLastLevel(lastLevel);
    nextLevelContext.setNextLevel(nextLevel);
    sendNextPrev(text);
}
```

使用示例：

```javascript
function level1() {
    cm.sendNextLevel("2", "这是第一个只有下一步的对话");
}

function level2() {
    // 点击上一步会自动调用level1，点击下一步会自动调用level3
    cm.sendLastNextLevel("1", "3", "这是一个有上一步和下一步的对话");
}

function level3() {
    cm.sendLastLevel("2", "这是一个只有上一步的对话");
}
```

### sendOkLevel

接口方法：

```java
/**
 * 只有ok按钮的对话
 * 对应sendOk
 *
 * @param nextLevel 点击ok的下一步方法
 * @param text      对话内容
 */
public void sendOkLevel(String nextLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_OK);
    nextLevelContext.setNextLevel(nextLevel);
    sendOk(text);
}
```

使用示例：

```javascript
function test() {
   // 点击ok，会自动调用levelDispose方法，和sendNextLevel一样
   cm.sendNextLevel("Dispose", "这是一个只有ok按钮的方法");
}


function levelDispose() {
    cm.dispose();
}
```

### sendSelectLevel

接口方法：

```java
/**
 * 多个选项的对话，选择后自动路由到level + selection对应的方法
 * 对应sendSimple
 *
 * @param text 对话内容
 */
public void sendSelectLevel(String text) {
    sendSelectLevel("", text);
}

/**
 * 多个选项的对话，选择后自动路由到level + prefix + selection对应的方法
 * 对应sendSimple
 *
 * @param prefix 方法前缀，如果脚本有多次要选择的地方，可以通过不同的前缀区分
 * @param text   对话内容
 */
public void sendSelectLevel(String prefix, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_SELECT);
    nextLevelContext.setPrefix(prefix);
    sendSimple(text);
}
```

使用示例：

```javascript
function test1() {
    // 玩家选择1，会自动调用level0，玩家选择2，会自动调用level1
    cm.sendSelectLevel("#L0#选项1#l\r\n#L1#选项2#l");
}


function level0() {
    cm.sendOk("你选择了选项1");
}

function level1() {
    cm.sendOk("你选择了选项2");
}


function test2() {
    // 玩家选择1，会自动调用levelSelect0，玩家选择2，会自动调用levelSelect1
    cm.sendSelectLevel("Select", "#L0#选项1#l\r\n#L1#选项2#l");
}


function levelSelect0() {
    cm.sendOk("你选择了选项1");
}

function levelSelect1() {
    cm.sendOk("你选择了选项2");
}
```

### getInputNumberLevel

接口方法：

```java
/**
 * 获取玩家输入数字的对话
 * 对应sendGetNumber
 *
 * @param nextLevel 下一步方法
 * @param text      对话内容
 * @param def       默认值
 * @param min       最小值
 * @param max       最大值
 */
public void getInputNumberLevel(String nextLevel, String text, int def, int min, int max) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.GET_INPUT_NUMBER);
    nextLevelContext.setNextLevel(nextLevel);
    sendGetNumber(text, def, min, max);
}
```

使用示例：

```javascript
function test() {
    // 玩家输完数字后，会自动调用level1，并且将输入的数字传入
    cm.getInputNumberLevel("1", "请输入一个数字", 0, 0, 99);
}

function level1(inputNum) {
    cm.sendOk("你输入的数字是：" + inputNum);
}
```

### getInputTextLevel

接口方法：

```java
/**
 * 获取玩家输入字符串的对话
 * 对应sendGetText
 *
 * @param nextLevel 下一步方法
 * @param text      对话内容
 */
public void getInputTextLevel(String nextLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.GET_INPUT_TEXT);
    nextLevelContext.setNextLevel(nextLevel);
    sendGetText(text);
}
```

使用示例：

```javascript
function test() {
    // 玩家输完数字后，会自动调用level1，并且将输入的字符串传入
    cm.getInputTextLevel("1", "请输入一个字符串");
}

function level1(inputText) {
    cm.sendOk("你输入的字符串是：" + inputText);
}
```

### sendAcceptDeclineLevel

接口方法：

```java
/**
 * 有接受和拒绝的对话
 * 对应sendAcceptDecline
 *
 * @param decLineLevel 拒绝方法
 * @param acceptLevel  接受方法
 * @param text         对话内容
 */
public void sendAcceptDeclineLevel(String decLineLevel, String acceptLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_ACCEPT_DECLINE);
    nextLevelContext.setLastLevel(decLineLevel);
    nextLevelContext.setNextLevel(acceptLevel);
    sendAcceptDecline(text);
}
```

使用示例：

```javascript
function level1() {
    cm.dispose();
}

function level2() {
    // 点击拒绝会自动调用level1，点击接受会自动调用level3
    cm.sendAcceptDeclineLevel("1", "3", "这是一个有接受和拒绝的对话");
}

function level3() {
    cm.sendOk("你点了接受");
}
```

### sendYesNoLevel

接口方法：

```java
/**
 * 有是和否的对话
 * 对应sendYesNo
 *
 * @param noLevel  否方法
 * @param yesLevel 是方法
 * @param text     对话内容
 */
public void sendYesNoLevel(String noLevel, String yesLevel, String text) {
    nextLevelContext.clear();
    nextLevelContext.setLevelType(NextLevelType.SEND_YES_NO);
    nextLevelContext.setLastLevel(noLevel);
    nextLevelContext.setNextLevel(yesLevel);
    sendYesNo(text);
}
```

使用示例：

```javascript
function level1() {
    cm.dispose();
}

function level2() {
    // 点击否会自动调用level1，点击是会自动调用level3
    cm.sendAcceptDeclineLevel("1", "3", "这是一个有接受和拒绝的对话");
}

function level3() {
    cm.sendOk("你点了是");
}
```

## 示例

> 有状态示例：https://github.com/BeiDouMS/BeiDou-Server/blob/master/gms-server/scripts-zh-CN/BeiDouSpecial/Example1.js
> 
> NextLevel示例：https://github.com/BeiDouMS/BeiDou-Server/blob/master/gms-server/scripts-zh-CN/BeiDouSpecial/Example2.js

> 原版汉斯脚本：https://github.com/BeiDouMS/BeiDou-Server/blob/master/gms-server/scripts-zh-CN/npc/1032001.js
> 
> NextLevel改造的汉斯脚本：https://github.com/BeiDouMS/BeiDou-Server/blob/master/gms-server/scripts-zh-CN/npc/1032001_nextLevel.js
