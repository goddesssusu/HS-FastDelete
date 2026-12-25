HS-FastDelete 1.5.0
==================
HubeSoft – MIT 许可证 – https://hubesoft.de

快速删除文件和文件夹——永久删除或移入回收站。

HS-FastDelete（简称 HS-fDel）删除含有大量文件的大型文件夹。可通过图形
界面、资源管理器右键菜单或命令行使用。永久删除会绕过回收站，无法撤销。

安装
----
系统要求：Windows 10 或 Windows 11（64 位）。

安装版（推荐）：
  运行 HS-FastDelete_Setup.exe 并按向导操作。默认仅为当前用户安装，通常
  不需要管理员权限。可选择添加资源管理器右键菜单。可在 Windows“设置 >
  应用”中卸载。

便携版：
  解压 HS-FastDelete.zip，双击运行 HS-FastDelete.exe。

关于 Windows SmartScreen：
  程序和安装包未进行数字签名。首次运行时 Windows 可能显示“Windows 已保护
  你的电脑”。请确认文件来自本项目的 GitHub 发布页，再选择“更多信息 > 仍
  要运行”。

语言
----
支持简体中文、英语、德语、西班牙语和法语。首次启动时跟随 Windows 显示语言，
其他语言默认使用英语。可在“语言”菜单中切换。命令行单次启动可使用：
  /lang:de|en|es|fr|zh-Hans

使用
----
1. 将文件或文件夹拖入窗口，或点击“添加文件”“添加文件夹”；也可在资源管理器
   中右键选择“使用 HS-FastDelete 删除”。
2. 选择“移入回收站”或“永久删除”。网络驱动器和可移动驱动器没有回收站，
   只能永久删除。
3. 点击“删除”。永久删除前默认会再次确认，可在“工具 > 永久删除前确认”中
   关闭确认。
4. “查看日志”会打开最近一次删除操作的日志。

永久删除时不会预先统计整个文件夹，而是并行处理其中的文件。文件没有被其他
程序占用时，NTFS 会释放其磁盘簇；删除不会覆盖文件内容。文件数量、驱动器类型
和性能都会影响实际耗时。

只读文件：
  默认不会永久删除只读文件；这些文件会保留，并列在日志中。如要同时删除，
  在“工具”菜单中启用“删除只读文件（移除只读属性）”，或在命令行使用
  /readonly。移入回收站时不会应用此选项。

已保存的预设（*.fdel）：
  “文件 > 保存预设”会保存路径、删除方式、线程数、重试次数和完成后是否关闭
  窗口。每行一个路径；路径最后部分可用 * 和 ? 通配符。以后可重新打开预设，
  或通过 Windows 任务计划程序运行：
    HS-fDel.exe "D:\Presets\Cleanup.fdel" /yes /silent   （无窗口）
    HS-FastDelete.exe "D:\Presets\Cleanup.fdel" /auto    （显示窗口）
  自动运行不会询问确认。网络驱动器上的内容只会在预设指定永久删除时处理。

资源管理器右键菜单：
  安装时或在“工具 > 添加到资源管理器右键菜单”中启用。右键菜单会显示
  “使用 HS-FastDelete 删除”。Windows 11 中位于“显示更多选项”（Shift+F10）下。

命令行（无窗口，适用于脚本）：
  HS-fDel.exe <路径> [<路径> ...] [/recycle | /permanent] [/yes]
              [/parallel:<n>] [/silent]
  HS-fDel.exe <预设文件.fdel> [/yes] [/silent]
  HS-fDel.exe /contextmenu:on | /contextmenu:off

其他选项：
  /readonly        同时删除只读文件
  /retry:<n>       出错后最多再尝试 n 轮（0–100）
  /save:<文件.fdel> 保存预设，不执行删除
  /nolog           不写日志
  /lang:de|en|es|fr|zh-Hans 指定此次运行的语言
  /?               显示完整帮助

日志：
  每次操作都会记录项目、结果、开始和结束时间、耗时与错误。日志保存在：
  %LOCALAPPDATA%\HubeSoft\HS-FastDelete\Protokolle
  最多保留最近 200 个日志。

安全：
  - 符号链接和目录联接只删除链接本身，不会遍历到目标。
  - 不会删除驱动器、共享根目录、Windows 系统目录、程序目录或用户主目录。
  - 永久删除无法撤销；开始前请确认所选路径。

许可证
------
HS-FastDelete 使用 MIT 许可证，Copyright © 2026 HubeSoft（详见 LICENSE.txt）。

程序主页：https://hubesoft.de/projekte/hs-fastdelete/
项目说明：https://github.com/goddesssusu/HS-FastDelete/blob/main/README.zh-Hans.md

版本
----
1.5.0  预设文件（*.fdel）现在使用英文键名（Mode、Close、Retries）。仍可打开
       使用旧德语键名的预设。
