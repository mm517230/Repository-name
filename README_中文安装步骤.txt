澳彩助手 Android 项目 V1.6

本压缩包是用于生成 APK 的 Android Studio 项目源码，不是可直接安装的 APK。

【推荐：用 GitHub Actions 在线生成 APK】
1. 在手机浏览器登录 GitHub，打开自己的仓库 mm517230/Repository-name。
2. 先下载并解压本 ZIP。进入解压后的 aocai_android_v16 文件夹。
3. 将文件夹里的内容上传到仓库 main 分支的根目录（注意上传的是文件夹内的内容，不是外层文件夹本身）。
4. 如果 GitHub 手机网页不方便一次上传整个文件夹，建议在电脑浏览器操作；也可以使用 GitHub Desktop。
5. 上传完成后，打开仓库顶部的 Actions。
6. 选择 “Build Android APK” 工作流，点击 Run workflow；如果上传时自动触发了构建，等待已有运行结束即可。
7. 构建成功后，进入该次运行页面最下方 Artifacts，下载 AocaiAssistant-v1.6-debug.zip。
8. 解压下载的 Artifact，得到 app-debug.apk，将 APK 传到安卓手机并点击安装。
9. 如果手机提示“禁止安装未知来源应用”，按系统提示允许当前浏览器或文件管理器安装，然后重新点击 APK。

【项目版本】
应用名称：澳彩助手
版本：1.6（versionCode 16）
最低 Android：Android 6.0（API 23）

注意：本项目通过 Android WebView 加载 app/src/main/assets/index.html。若后续修改网页功能，需要同步替换该文件，再重新运行 Actions 构建。
