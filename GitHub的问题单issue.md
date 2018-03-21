1. 需求说明

Issue可分为以下三类单
需求单(feature)、 bug 报告单(bug)、事务单（affair）

标签分类

feature(绿色)
bug（红色）
affair(蓝色)


2. 操作说明

2.1 提交关联issue

当你提交一个commit的时候, 在commit message里面使用
================================
#issue, 比如#8,
================================
github就会自动关联issue 8跟这个commit. 
当然在github上面写comment的时候使用这个也是有效的.

2.2 那么如何跟随着commit关闭一个issue呢? 
在confirm merge的时候可以使用一下命令来关闭相关issue:
================================
    fixes #xxx
    fixed #xxx
    fix #xxx
    closes #xxx
    close #xxx
    closed #xxx
================================

2.3 git提交规则

commit message 应该是清晰明了，说明本次提交的目的。这样才有利于版本控制。

格式化的提交信息有诸多好处，本文将整理一套自己用的提交信息格式，并在以后的项目中应用起来。
格式

提交信息包括三个部分：Header，Body 和 Footer。
---------------------------------------------------------------------------
<Header>

<Body>

<Footer>
---------------------------------------------------------------------------
其中，Header 是必需的，Body 和 Footer 可以省略。

Header
Header部分只有一行，包括俩个字段：type（必需）和subject（必需）。
<type>: <subject>

type
type用于说明 commit 的类别，可以使用如下类别：
    feat：新功能（feature）
    fix：修补bug
    doc：文档（documentation）
    style： 格式（不影响代码运行的变动）
    refactor：重构（即不是新增功能，也不是修改bug的代码变动）
    test：增加测试
    chore：构建过程或辅助工具的变动

subject

subject是 commit 目的的简短描述。

    以动词开头，使用第一人称现在时，比如change，而不是changed或changes
    第一个字母小写
    结尾不加句号（。）

Body

Body 部分是对本次 commit 的详细描述，可以分成多行。下面是一个范例。

More detailed explanatory text, if necessary.  Wrap it to 
about 72 characters or so. 

Further paragraphs come after blank lines.

- Bullet points are okay, too
- Use a hanging indent

注意：应该说明代码变动的动机，以及与以前行为的对比。

Footer

Footer 部分只用于两种情况：

    关联 Issue
    关闭 Issue

2.4 关联 Issue

本次提交如果和某个issue有关系则需要写上这个，格式如下：

Issue #1, #2, #3

2.5 关闭 Issue

如果当前提交信息解决了某个issue，那么可以在 Footer 部分关闭这个 issue，关闭的格式如下：

Close #1, #2, #3

2.6 feat: 添加了分享功能

给每篇博文添加了分享功能

- 添加分享到微博功能
- 添加分享到微信功能
- 添加分享到朋友圈功能

Issue #1, #2
Close #1

上面的提交信息应该能够自解释自己的意思了。


3. 总结说明