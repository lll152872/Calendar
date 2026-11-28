# Fossify Calendar fork（按事件标记的全屏闹钟）

fork: https://github.com/lll152872/Calendar
本地分支: main

## 行为
- 事件 DESCRIPTION 里包含 `[zot:alarm]` 或 `[zot:a]`（不区分大小写）时，
  该事件的提醒走全屏闹钟：通知 setFullScreenIntent，EventActivity 亮屏并显示在锁屏上。
- 没有标记的事件只走普通通知，绝不弹全屏。

## 改动
- `extensions/Event.kt`：新增 `Event.isZotAlarm()` 判断描述标记
- `extensions/Context.kt`：`getNotification` / `getPendingIntent` 改为按事件标记判断
- `AndroidManifest.xml`：保留 USE_FULL_SCREEN_INTENT
- `activities/EventActivity.kt`：收到 FULL_SCREEN_ALARM extra 时 setShowWhenLocked / turnScreenOn
- `.github/workflows/build-apk.yml`：push 到 main 自动 `assembleFossDebug` 并上传 artifact

## 用法示例
事件描述写：

```
会议材料见附件
[zot:alarm]
```

## 构建
每次 push 到 main，GitHub Actions 构建 debug APK（artifact: fossify-calendar-debug）。