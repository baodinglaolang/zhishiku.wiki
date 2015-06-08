在Android SDK Tool r19之后， Export的时候遇到xxx is not translated in yyy, zzz的问题。
例如说"auto_exit" is not translated in zh, zh_CN.
这是因为Android SDK Tool 將 ANDROID_LINT_COMPLETE_REGIONS 改为了需要检查。

就是将lint检查器的报错范围修改掉，在Eclipse中的具体操作步骤为：Preference —— Android —— Lint Error Checking —— Correctness: Messages —— MissingTranslation，如果无法找到可以使用搜索，最后选中MissingTranslation，将Severity选项由Fetal改为Warning即可。这样Lint 工具在检查我们的代码的时候就不会提示 error 了，只会给我们警告（话说我们的警告还少吗）。